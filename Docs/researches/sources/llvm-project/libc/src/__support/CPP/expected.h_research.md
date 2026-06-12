# Research: sources/llvm-project/libc/src/__support/CPP/expected.h

## Purpose
Provides a minimal `expected`/`unexpected` value holder for success-or-error returns.

## Important APIs/Data Structures
Defines `unexpected<T>` with `error()` and `expected<T, E>` with constructors from success or unexpected, `has_value`, `value`, `error`, bool conversion, dereference, and arrow.

## Control Flow
Construction selects the active union member and records `is_expected`; accessors return the corresponding member without runtime checking.

## Dependencies
Depends only on libc attributes/config macros.

## Integration Points
Used by support abstractions such as `error_or` that need a compact expected-like API.

## Risks
No destructor management for non-trivial union members and no checked access; intended for simple value/error types.

## Test/Build Signals
CMake target `expected`; tests should cover success/error construction and const access.
