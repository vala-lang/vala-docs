# 2.7. Language Elements

## 2.7.1. Methods

Functions are called **methods** in Vala, regardless of whether they are
defined inside a class or not. From now on we will stick to the term
**method**.

```vala
int method_name (int arg1, Object arg2) {
    return 1;
}
```

This code defines a method, having the name `method_name`, taking two
arguments, one an integer and the other an `Object` (the first passed by
value, the second as a reference as described). The method will return
an integer, which in this case is 1.

All Vala methods are C functions, and therefore take an arbitrary number
of arguments and return one value (or none if the method is declared
`void`). They may approximate more return values by placing data in
locations known to the calling code. Details of how to do this are in
the "Parameter Directions" section in the advanced part of this
tutorial.

The naming convention for methods in Vala is `all_lower_case` with
underscores as word separators. This may be a little bit unfamiliar to
C# or Java programmers who are accustomed to `CamelCase` or
`mixedCamelCase` method names. But with this style you will be
consistent with other Vala and C/GObject libraries.

It is not possible to have multiple methods with the same name but
different signature within the same scope ("method overloading"):

```vala
void draw (string text) { }
void draw (Shape shape) { }  // not possible
```

This is due to the fact that libraries produced with Vala are intended
to be usable for C programmers as well. In Vala, you would do something
like this instead:

```vala
void draw_text (string text) { }
void draw_shape (Shape shape) { }
```

By choosing slightly different names you can avoid a name clash. In
languages that support method overloading it is often used for providing
convenience methods with less parameters that chain up to the most
general method:

```vala
void f (int x, string s, double z) { }
void f (int x, string s) { f (x, s, 0.5); }  // not possible
void f (int x) { f (x, "hello"); }           // not possible
```

In this case you can use
Vala's default argument feature for method parameters in order to achieve a similar behavior with just one method.  
You can define default values for the last parameters of a method, so that you don't
have to pass them explicitly to a method call:

```vala
void f (int x, string s = "hello", double z = 0.5) { }
```

Some possible calls of this method might be:

```vala
f (2);
f (2, "hi");
f (2, "hi", 0.75);
```

It's even possible to define methods with real variable-length argument lists (`varargs`) like `stdout.printf ()`, 
although not necessarily recommended.  You will learn how to do that later.  
Vala performs a basic nullability check on the method parameters and return values.  
If it is allowable for a method parameter or a return value to be `null`, the type symbol should be postfixed with a `?` 
modifier.  This extra information helps the Vala compiler to perform static checks and to add runtime assertions on the 
preconditions of the methods, which may help in avoiding related errors such as dereferencing a `null`
reference.
```vala
string? method_name (string? text, Foo? foo, Bar bar) {
    // ...
}
```
In this example `text`, `foo` and the return value may be `null`, however, `bar` must not be `null`.

## 2.7.2. Delegates
```vala     
delegate void DelegateType (int a);
```
Delegates represent methods, allowing chunks of code to be passed around like objects.  
The example above defines a new type named `DelegateType` which represents methods taking an `int` and not returning a 
value.  Any method that matches this signature may be assigned to a variable of this type or passed as a method argument 
of this type.

```vala     
delegate void DelegateType (int a);

void f1 (int a) {
    stdout.printf ("%d\n", a);
}

void f2 (DelegateType d, int a) {
    d (a);       // Calling a delegate
}

void main () {
    f2 (f1, 5);  // Passing a method as delegate argument to another method
}
```
This code will execute the method `f2`, passing in a reference to method `f1` and the number 5.
`f2` will then execute the method `f1`, passing it the number.  
Delegates may also be created locally. A member method can also be assigned to a delegate, e.g.
```vala     
class Foo {
    public void f1 (int a) {
        stdout.printf ("a = %d\n", a);
    }
    delegate void DelegateType (int a);
    
    public static int main (string[] args) {
        Foo foo = new Foo ();
        DelegateType d1 = foo.f1;
        d1 (10);
        return 0;
    }    
}
```
More samples in the [Delegates section of the Vala Reference Manual](https://gnome.pages.gitlab.gnome.org/vala/manual/delegates.html).  

## 2.7.3. Anonymous Methods / Closures (Lambda Expressions) {#_2-7-3-anonymous-methods-closures}

```vala     
(a) => { stdout.printf ("%d\n", a); }
```

An **anonymous method**, also known as **lambda expression**, **function literal** or **closure**, can be defined in Vala with 
the `=>` operator. The parameter list is on the left hand side of the operator, the method body on the right hand side.  
An anonymous method standing by itself like the one above does not make much sense.  
It is only useful if you assign it directly to a variable of a delegate type or pass it as a method argument to another 
method.  Notice that neither parameter nor return types are explicitly given.  
Instead the types are inferred from the signature of the delegate it is used with.  
Assigning an anonymous method to a delegate variable:

```vala     
delegate void PrintIntFunc (int a);

void main () {
    PrintIntFunc p1 = (a) => { stdout.printf ("%d\n", a);};
    p1 (10);

    // Curly braces are optional if the body contains only one statement:
    PrintIntFunc p2 = (a) => stdout.printf ("%d\n", a);
    p2 (20);
}
```
Passing an anonymous method to another method:

```vala     
delegate int Comparator (int a, int b);

void my_sorting_algorithm (int[] data, Comparator compare) {
    // ... ``compare`` is called somewhere in here ...
}

void main () {
    int[] data = { 3, 9, 2, 7, 5 };
    // An anonymous method is passed as the second argument:
    my_sorting_algorithm (data, (a, b) => {
        if (a < b) return -1;
        if (a > b) return 1;
        return 0;
    });
}
```
Anonymous methods are real [Closures](http://en.wikipedia.org/wiki/Closure_(computer_science)). 
This means you can access the local variables of the outer method within the lambda expression:

```vala     
delegate int IntOperation (int i);     

IntOperation curried_add (int a) {        
    return (b) => a + b;  // ``a`` is an outer variable    
}     

void main () {        
    stdout.printf ("2 + 4 = %d\n", curried_add (2) (4));    
}  
```

In this example `curried_add` (see [Currying](http://en.wikipedia.org/wiki/Currying)) returns a newly created method 
that preserves the value of `a`. This returned method is directly called afterwards with 4 as argument 
resulting in the sum of the two numbers.  

## 2.7.4. Nested Functions {#_2-7-4-nested-functions}

A function can be defined inside another function or method. A nested
function is only visible to the code of the function that contains it, so
it lets you split up a complicated method into smaller parts without making
those parts available to the rest of the program. It can also read and
modify the local variables of the enclosing method:

```vala
int sum_of_squares (int[] values) {
    int total = 0;

    int square (int x) {
        return x * x;
    }

    void add (int x) {
        total += square (x);   // ``total`` belongs to the enclosing method
    }

    foreach (int v in values) {
        add (v);
    }
    return total;
}

void main () {
    stdout.printf ("%d\n", sum_of_squares ({ 1, 2, 3 }));   // prints 14
}
```

Trying to call `square` or `add` from `main` is a compile error, because they
only exist inside `sum_of_squares`.

A nested function behaves like a lambda expression (see
[Anonymous Methods / Closures](#_2-7-3-anonymous-methods-closures)) assigned
to a local variable. Unlike a lambda, it has a name and explicit parameter
and return types. This makes it useful when the same callback is needed in
more than one place, since a lambda would have to be written out again each
time. Here one nested function is the completion callback for two
asynchronous writes:

```vala
void write_streams (OutputStream stream1, OutputStream stream2, uint8[] data) {
    void on_written (Object? object_source, AsyncResult result) {
        OutputStream stream = object_source as OutputStream;
        try {
            ssize_t size = stream.write_async.end (result);
            stdout.printf (@"Written $size bytes\n");
        } catch (Error e) {
            stderr.printf ("Error writing to stream: %s", e.message);
        }
    }

    stream1.write_async.begin (data, Priority.DEFAULT, null, on_written);
    stream2.write_async.begin (data, Priority.DEFAULT, null, on_written);
}
```

::: info Note

Nested functions are an experimental feature. `valac` prints the warning
"local functions are experimental" unless you pass `--enable-experimental`.

Because they work like lambdas, a nested function can't call itself
recursively.
:::

## 2.7.5. Namespaces

```vala     
namespace NameSpaceName {        
    // ...    
}
```

Everything between the braces in this statement is in the namespace `NameSpaceName` and must be referenced as such.  
Any code outside this namespace must either use qualified names for anything within the name of the namespace, or be in 
a file with an appropriate `using` declaration in order to import this namespace:

```vala     
using NameSpaceName;     

// ...
```

For example, if the namespace `Gtk` is imported with `using Gtk;` you can simply write `Window` instead of `Gtk.Window`. 
A fully qualified name would only be necessary in case of ambiguity, for example between `GLib.Object` and `Gtk.Object`.  
The namespace `GLib` is imported by default.  Imagine an invisible `using GLib;` line at the beginning of every Vala 
file.  Everything that you don't put into a separate namespace will land in the anonymous global namespace. 
If you have to reference the global namespace explicitly due to ambiguity you can do that with the `global::` prefix.

Namespaces can be nested, either by nesting one declaration inside
another, or by giving a name of the form `NameSpace1.NameSpace2`.

Several other types of definition can declare themselves to be inside a
namespace by following the same naming convention, e.g. `class
NameSpace1.Test { ... }`. Note that when doing this, the
final namespace of the definition will be the one the declaration is
nested in plus the namespaces declared in the definition.

## 2.7.6. Structs

```vala
struct StructName {
    public int a;
}
```

defines a `struct` type, i.e., a compound value type. A Vala
struct may have methods in a limited way and also may have private
members, meaning the explicit `public` access modifier is
required.

```vala
struct Color {
    double red;
    double green;
    double blue;
}
```

This is how you can initialize a struct:

```vala
// without type inference
Color c1 = Color ();  // or Color c1 = {};
Color c2 = { 0.5, 0.5, 1.0 };
Color c3 = Color () {
    red = 0.5,
    green = 0.5,
    blue = 1.0
};

// with type inference
var c4 = Color ();
var c5 = Color () {
    red = 0.5,
    green = 0.5,
    blue = 1.0
};
```

Structs can have methods: 

```vala
struct Point {
    public double x;
    public double y;

    public double distance_to (Point other) {
        return Math.sqrt ((x - other.x) * (x - other.x) + (y - other.y) * (y - other.y));
    }
}

void main () {
    Point p1 = { 1.0, 2.0 };
    Point p2 = { 4.0, 6.0 };

    p1.distance_to (p2);  // returns 5.0
}
```

Structs are stack/inline allocated and copied on assignment.

To define an array of structs, please see the
[FAQ](../../../faq#how-do-i-create-an-array-of-structs)


## 2.7.7. Enums

Enums are a way to define a set of named integer constants. They are useful for defining a set of related values that are not necessarily sequential. For example, the following code defines an enum named `EnumName` with three values:

```vala
enum EnumName {
    VALUE1,
    VALUE2,
    VALUE3
}
```

The values of the enum are accessed by the name of the enum followed by a period and the name of the value, e.g. `EnumName.VALUE1`.


An enum can contain methods:

```vala
enum EnumName {
    VALUE1,
    VALUE2,
    VALUE3;

    public unowned string to_string () {
        switch (this) {
            case VALUE1: return "Value 1";
            case VALUE2: return "Value 2";
            case VALUE3: return "Value 3";
            default: return "Unknown";
        }
    }
}

void main () {
    print (EnumName.VALUE1.to_string ());  // prints "Value 1"
    print (EnumName.VALUE2.to_string ());  // prints "Value 2"
    print (EnumName.VALUE3.to_string ());  // prints "Value 3"
}
```


::: info Note

An enum can be declared inside a class

:::


## 2.7.8. Flags

Enums can be used like flags by using the `[Flags]` attribute on the enum definition.
Each value is then given its own bit (1, 2, 4 and so on). Combine values using the bitwise OR operator `|` and check if a value is set using the `in` operator.

For example:

```vala
[Flags]
enum MyFlags {
    FLAG1,
    FLAG2,
    FLAG3
}

void main () {
    MyFlags flags;

    flags = MyFlags.FLAG1 | MyFlags.FLAG3;

    if (MyFlags.FLAG1 in flags)
        print ("FLAG1 is set");
    if (MyFlags.FLAG2 in flags)
        print ("FLAG2 is set");
    if (MyFlags.FLAG3 in flags)
        print ("FLAG3 is set");
}
```

| Expression | Description |
|------------|-------------|
| `a \| b` | The flags set in either `a` or `b` |
| `a & b` | The flags set in both `a` and `b` |
| `a ^ b` | The flags set in exactly one of `a` and `b` |
| `flags \|= a` | Adds the flags in `a` |
| `flags &= ~a` | Removes the flags in `a` |
| `a in flags` | Checks that every flag in `a` is set |

::: warning

Don't use `+`, `-`, `+=` or `-=` with flags. They do ordinary integer arithmetic,
so adding a flag that is already set, or removing one that isn't, gives the wrong value.
For example, `MyFlags.FLAG1 + MyFlags.FLAG1` is equal to `MyFlags.FLAG2`.

:::


## 2.7.9. Classes

```vala
class ClassName : SuperClassName, InterfaceName {
}
```

Defines a class, i.e. a reference type. In contrast to structs,
instances of classes are heap allocated. There is much more syntax
related to classes, which is discussed more fully in the section about
object-oriented programming.

[3. Object Oriented Programming](../03-00-object-oriented-programming) and [3.1. Basics](../03-00-object-oriented-programming/03-01-basics)

## 2.7.10. Interfaces

```vala
interface InterfaceName : SuperInterfaceName {
}
```

Defines an interface, i.e., a non-instantiable type. In order to create
an instance of an interface, you must first implement its abstract
methods in a non-abstract class. Vala interfaces are more powerful than
Java or C# interfaces. In fact, they can be used as
[mixins](https://en.wikipedia.org/wiki/Mixin). The details of interfaces
are described in the section about object-oriented programming.
