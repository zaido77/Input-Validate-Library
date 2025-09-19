# Input Validation Library

`clsInputValidate` is a lightweight, header-only C++ utility class that provides robust input validation methods for numbers, strings, and dates. It ensures user input is always valid by re-prompting until the user enters the correct type or value. The library also provides range checking, positivity checks, and date validation.

## Features

- **Range Checking**
  - Validate if a number is between two values (`short`, `int`, `float`, `double`)
  - Validate if a `clsDate` lies between two dates

- **Safe Input Reading**
  - Read integers safely with error handling
  - Read doubles safely with error handling
  - Read strings (including whitespace)

- **Specialized Validation**
  - Read integers/doubles restricted to a range
  - Read positive integers/doubles only
  - Validate if a date is correct (`clsDate::IsValid`)

## How to Use

Simply include the `clsInputValidate.h` header file in your project.  
Most methods are **static**, so they can be called directly without creating an object.

## Example

```cpp
#include <iostream>
#include "clsInputValidate.h"

int main()
{
    // --- Integer Input ---
    std::cout << "Enter an integer: ";
    int number = clsInputValidate::ReadIntNumber();
    std::cout << "You entered: " << number << std::endl;

    // --- Integer within Range ---
    std::cout << "Enter a number between 10 and 20: ";
    int ranged = clsInputValidate::ReadIntNumberBetween(10, 20);
    std::cout << "Valid number: " << ranged << std::endl;

    // --- Positive Integer ---
    std::cout << "Enter a positive integer: ";
    int positive = clsInputValidate::ReadPositiveIntNumber(1, 100);
    std::cout << "Positive number: " << positive << std::endl;

    // --- Double Input ---
    std::cout << "Enter a decimal number: ";
    double dbl = clsInputValidate::ReadDblNumber();
    std::cout << "You entered: " << dbl << std::endl;

    // --- String Input ---
    clsInputValidate validator;
    std::string name = validator.ReadString("Enter your name: ");
    std::cout << "Hello, " << name << "!" << std::endl;

    return 0;
}
