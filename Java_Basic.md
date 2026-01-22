
---

# 📘 JAVA – INTRODUCTION & BASICS (DETAILED NOTES)

---

## 1️⃣ Introduction to Java

### 🔹 What is Java?

Java is a **high-level**, **object-oriented**, **platform-independent** programming language developed by **James Gosling** at **Sun Microsystems (1995)**.

Java follows the principle:

> **“Write Once, Run Anywhere (WORA)”**

This is possible because Java programs run on the **JVM (Java Virtual Machine)**.

---

### 🔹 Why Java is Platform Independent?

* Java code is compiled into **bytecode**
* Bytecode runs on JVM
* JVM is available for Windows, Linux, Mac, etc.

```
Java Code → Compiler → Bytecode → JVM → Output
```

---

### 🔹 Features of Java

* ✔ Object-Oriented
* ✔ Platform Independent
* ✔ Secure
* ✔ Robust
* ✔ Multithreaded
* ✔ Portable
* ✔ High Performance
* ✔ Distributed

---

### 🔹 Applications of Java

* Web Applications (Spring, Hibernate)
* Mobile Apps (Android)
* Enterprise Applications
* Banking Systems
* Game Development
* Cloud Applications

---

### 🔹 Java Program Structure

```java
class Hello {
    public static void main(String[] args) {
        System.out.println("Hello Java");
    }
}
```

**Explanation:**

* `class` → Blueprint
* `main()` → Entry point
* `System.out.println()` → Print output

---

## 2️⃣ Variables in Java

### 🔹 What is a Variable?

A variable is a **container** used to store data in memory.

```java
int age = 20;
```

* `int` → data type
* `age` → variable name
* `20` → value

---

### 🔹 Rules for Naming Variables

✔ Must start with letter, `_` or `$`
❌ Cannot start with number
❌ Cannot use keywords

✔ Valid:

```java
int age;
int _marks;
int $salary;
```

❌ Invalid:

```java
int 1age;
int class;
```

---

### 🔹 Types of Variables in Java

### 1️⃣ Local Variable

* Declared inside method
* No default value

```java
void show() {
    int x = 10;
}
```

---

### 2️⃣ Instance Variable

* Declared inside class
* Outside methods
* Each object has its own copy

```java
class Student {
    int roll;
}
```

---

### 3️⃣ Static Variable

* Declared using `static`
* Shared among all objects

```java
class College {
    static String name = "ABC College";
}
```

---

## 3️⃣ Data Types in Java (DETAILED)

### 🔹 What is Data Type?

A data type defines:

* Type of data
* Memory size
* Range of values

---

## 🔸 Types of Data Types

### 1️⃣ Primitive Data Types (8 types)

| Type    | Size    | Range                |
| ------- | ------- | -------------------- |
| byte    | 1 byte  | -128 to 127          |
| short   | 2 bytes | -32,768 to 32,767    |
| int     | 4 bytes | -2³¹ to 2³¹-1        |
| long    | 8 bytes | Very large           |
| float   | 4 bytes | Decimal (6–7 digits) |
| double  | 8 bytes | Decimal (15 digits)  |
| char    | 2 bytes | Single character     |
| boolean | 1 bit   | true / false         |

---

### 🔹 Examples

```java
int a = 10;
float b = 10.5f;
double c = 99.99;
char ch = 'A';
boolean status = true;
```

---

### 🔹 Default Values of Data Types

| Data Type | Default Value |
| --------- | ------------- |
| int       | 0             |
| float     | 0.0           |
| double    | 0.0           |
| char      | '\u0000'      |
| boolean   | false         |
| reference | null          |

---

### 2️⃣ Non-Primitive Data Types

* String
* Array
* Class
* Interface

```java
String name = "Tanvir";
```

---

### 🔹 Difference: Primitive vs Non-Primitive

| Primitive    | Non-Primitive   |
| ------------ | --------------- |
| Stores value | Stores address  |
| Fixed size   | Dynamic size    |
| Faster       | Slightly slower |

---

## 4️⃣ Type Casting in Java

### 🔹 Implicit Casting (Widening)

```java
int a = 10;
double b = a;
```

---

### 🔹 Explicit Casting (Narrowing)

```java
double x = 10.5;
int y = (int)x;
```

---

## 5️⃣ Practice Questions (Important ⭐)

### 🔸 Basic Practice

1. Declare and print all primitive data types
2. Find default value of instance variables
3. Write program to swap two numbers
4. Convert `int` to `double`
5. Print ASCII value of character

---

### 🔸 Output Based

```java
int a = 10;
double b = a;
System.out.println(b);
```

```java
char ch = 'A';
int x = ch;
System.out.println(x);
```

---

## 6️⃣ MOST IMPORTANT INTERVIEW QUESTIONS ⭐⭐⭐

### Q1️⃣ Why Java is platform independent?

➡ Because Java uses **bytecode + JVM**

---

### Q2️⃣ Difference between `int` and `Integer`?

* `int` → primitive
* `Integer` → wrapper class

---

### Q3️⃣ Why char is 2 bytes in Java?

➡ Java uses **Unicode**, not ASCII

---

### Q4️⃣ What is default value of local variable?

➡ **No default value** (must initialize)

---

### Q5️⃣ Can we store decimal in int?

➡ No, only whole numbers

---

### Q6️⃣ Difference between float and double?

* float → 4 bytes
* double → 8 bytes (more precision)

---

### Q7️⃣ What is JVM?

➡ JVM executes bytecode and makes Java platform independent

---

### Q8️⃣ Is Java 100% object-oriented?

➡ ❌ No, because of **primitive data types**

---

### Q9️⃣ What happens if we don’t write main method?

➡ Program will not execute

---

### Q🔟 Why String is non-primitive?

➡ It stores reference, not value directly

---

## 7️⃣ Interview Tip (VERY IMPORTANT 🔥)

👉 **Most companies ask:**

* Data types range
* Difference between primitive & non-primitive
* Default values
* Type casting
* int vs Integer

Master these perfectly 💯

---

# 💻 JAVA PRACTICE CODING QUESTIONS

*(Intro, Variables, Data Types)*

---

## 🟢 LEVEL 1 – BASIC (Warm-up)

### 1️⃣ Print All Primitive Data Types

**Task:**
Declare variables of all 8 primitive data types and print them.

**Concept:** Data types, variables

---

### 2️⃣ Default Value Check

**Task:**
Create a class with instance variables of all data types and print them.

**Concept:** Default values, instance variables

---

### 3️⃣ Simple Calculator

**Task:**
Take two integers and print:

* Sum
* Difference
* Product
* Division

**Concept:** Variables, operators

---

### 4️⃣ Swap Two Numbers (Without 3rd Variable)

**Task:**
Swap two integers without using a third variable.

**Concept:** Variables, logic

---

### 5️⃣ ASCII Value of Character

**Task:**
Print ASCII value of a given character.

**Concept:** Type casting, char → int

---

## 🟡 LEVEL 2 – LOGIC BUILDING

### 6️⃣ Area of Circle

**Task:**
Calculate area of circle using `double`.

**Concept:** Data types, precision

---

### 7️⃣ Temperature Conversion

**Task:**
Convert Celsius to Fahrenheit.

**Formula:**
`F = (C × 9/5) + 32`

**Concept:** Type casting

---

### 8️⃣ Average of Three Numbers

**Task:**
Find average of three integers and print in `double`.

**Concept:** Type conversion

---

### 9️⃣ Check Data Type Size

**Task:**
Print size of:

* int
* float
* double
* char

**Hint:** Use wrapper classes

---

### 🔟 Explicit Type Casting

**Task:**
Convert:

* double → int
* int → byte

Print results.

**Concept:** Narrowing casting

---

## 🟠 LEVEL 3 – OUTPUT & TRICKY QUESTIONS

### 1️⃣1️⃣ Predict the Output

```java
byte b = 50;
b = (byte)(b * 2);
System.out.println(b);
```

**Concept:** Type promotion

---

### 1️⃣2️⃣ Character Addition

```java
char a = 'A';
char b = 'B';
System.out.println(a + b);
```

**Concept:** Implicit casting

---

### 1️⃣3️⃣ Boolean Logic

```java
boolean x = true;
System.out.println(x + " Java");
```

**Concept:** String + primitive

---

### 1️⃣4️⃣ Long Value Assignment

```java
long x = 10000000000;
System.out.println(x);
```

**Concept:** Literal suffix

---

### 1️⃣5️⃣ Float Precision

```java
float f = 7.5;
System.out.println(f);
```

**Concept:** Type compatibility

---

## 🔴 LEVEL 4 – INTERVIEW LEVEL CODING ⭐⭐⭐

### 1️⃣6️⃣ Check Integer Overflow

**Task:**
Add 1 to `Integer.MAX_VALUE` and print result.

**Concept:** Range, overflow

---

### 1️⃣7️⃣ Count Digits Using Only Variables

**Task:**
Count digits in a number using only variables (no loops).

**Concept:** Math, data types

---

### 1️⃣8️⃣ Compare Float & Double

**Task:**
Compare float and double values and print which is more accurate.

**Concept:** Precision

---

### 1️⃣9️⃣ Identify Variable Type

**Task:**
Write a program that prints whether a variable is:

* Primitive
* Non-Primitive

**Concept:** Understanding types

---

### 2️⃣0️⃣ Memory Usage Comparison

**Task:**
Print memory size of all primitive data types.

**Concept:** Wrapper classes

---

## 🔥 BONUS COMPANY-STYLE QUESTIONS

### 2️⃣1️⃣ Print Without Using Semicolon

**Task:**
Print “Hello Java” without using semicolon.

---

### 2️⃣2️⃣ Store Large Number

**Task:**
Store a number greater than `int` range and print it.

---

### 2️⃣3️⃣ Char to Uppercase

**Task:**
Convert lowercase char to uppercase without using inbuilt method.

---

### 2️⃣4️⃣ Boolean Flip

**Task:**
Change `true` to `false` without using condition.

---

### 2️⃣5️⃣ Declare Constants

**Task:**
Declare a constant PI and calculate circle area.

---
