# Research: sources/linux/include/linux/array_size.h

## Purpose
This header provides compile-time helpers for working with C arrays rather than pointers.

## Important APIs and Data Structures
`ARRAY_SIZE(arr)` returns the number of elements in an array by dividing total size by element size and adding `__must_be_array(arr)` to reject pointer arguments. `ARRAY_END(arr)` returns a pointer one past the last array element.

## Control Flow
There is no runtime control flow beyond constant expression evaluation. The compiler evaluates sizes and emits no code in common cases; misuse with pointers should fail through compiler checks from `__must_be_array`.

## Dependencies
It includes `linux/compiler.h` for `__must_be_array()`. It relies on `sizeof` semantics and compiler type checking.

## Integration Points
This is a generic helper used throughout kernel code for static tables, register maps, string arrays, and loop bounds. `ARRAY_END()` pairs naturally with pointer iteration.

## Risks
`ARRAY_SIZE()` must not be used on dynamically allocated memory or pointer parameters. `ARRAY_END()` inherits the same limitation and produces invalid bounds if passed a pointer. Very large arrays still depend on `size_t`-sized arithmetic in compiler expressions.

## Test and Build Signals
The most important signal is compile-time rejection of pointer misuse. Runtime behavior is normally covered indirectly by code that uses array bounds derived from these macros.
