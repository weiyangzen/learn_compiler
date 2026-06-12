# Research: sources/llvm-project/libcxx/test/std/input.output/iostream.format/output.streams/ostream.formatted/ostream.formatted.print/print_tests.h

## Purpose

This header centralizes reusable test cases for `std::print` and `std::println` ostream overloads.

## Important APIs and Data Structures

The important API is the template function `print_tests(TestFunction check, ExceptionTest check_exception)`. It calls user-supplied callbacks with expected output, format strings, and arguments, including escaped braces, positional arguments, many arguments, embedded NULs, Unicode strings, and invalid format strings.

## Control Flow

Callers provide a `check` function that performs output verification and a `check_exception` function that handles invalid-format expectations. `print_tests` then invokes those callbacks in a fixed sequence of representative formatting scenarios.

## Dependencies

The header intentionally has no includes and relies on includers to provide string literal suffixes and formatting-test helper types. It is protected by a conventional include guard.

## Integration Points

It integrates `print.pass.cpp` and `println.pass.cpp`, keeping common print-format coverage consistent between no-newline and newline-producing APIs.

## Risks

Risks include adding cases that require headers not included by all users, assuming runtime exceptions for format strings that are now compile-time ill-formed after P2216, or losing embedded-NUL/Unicode coverage.

## Test/Build Signals

Build signals are successful inclusion from the print and println tests. Runtime signal comes through the callbacks in those tests validating every shared case.
