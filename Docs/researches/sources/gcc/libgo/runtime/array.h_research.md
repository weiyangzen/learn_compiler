# Research: sources/gcc/libgo/runtime/array.h

## Purpose
This header defines libgo’s C representation of a Go slice/open array.

## Important APIs/Data Structures
The key structure is `struct __go_open_array` with `__values`, `__count`, and `__capacity`. The `intgo`-typed length/capacity fields mirror Go slice headers while keeping the C runtime ABI stable.

## Control Flow
There is no executable logic. The file contributes a data-layout contract used by many C runtime helpers that receive or return Go slices.

## Dependencies
It depends on `intgo` and related runtime type definitions coming from broader runtime headers.

## Integration Points
Many runtime and cgo-facing C files use this struct when exposing Go slices or arrays across the C boundary. It is a foundational ABI definition.

## Risks
Because it is an ABI header, even a small field-order or type-width change would break numerous cross-language call sites. The deliberate use of `intgo` rather than `size_t` reflects Go semantics and must remain consistent with the compiler.

## Test/Build Signals
Validation is mostly indirect: successful libgo/runtime build for supported targets plus runtime tests that exercise the exported symbol or startup path.
