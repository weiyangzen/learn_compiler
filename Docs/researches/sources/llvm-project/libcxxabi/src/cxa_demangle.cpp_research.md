# Research: sources/llvm-project/libcxxabi/src/cxa_demangle.cpp

## Purpose
Implements the exported `__cxa_demangle` ABI function using LLVM's Itanium demangler parser and output machinery.

## Important APIs/Data Structures
Defines `parse_discriminator`, debug-only `DumpVisitor`, `BumpPointerAllocator`, `DefaultAllocator`, `Demangler = ManglingParser<DefaultAllocator>`, demangle status constants, and exported `__cxa_demangle`.

## Control Flow
`__cxa_demangle` validates arguments, parses the mangled name into an AST, prints the AST into an `OutputBuffer` using either caller-provided or allocated storage, NUL-terminates output, updates the length pointer, sets optional status, and returns the buffer only on success.

## Dependencies
Includes LLVM demangle headers, libc++abi config/assertion support, C/C++ standard headers, and allocation functions used by output buffering.

## Integration Points
Called by external users through `abi::__cxa_demangle`, by terminate diagnostics, and by the demangler fuzzer.

## Risks
This file is sensitive to malformed input and allocation failures. It intentionally has code that should not be synchronized with LLVM after a marker, so local ABI wrapper behavior can diverge from upstream demangle internals.

## Test/Build Signals
Demangler unit tests, terminate-message tests, and fuzzing are key signals. Status values distinguish invalid arguments, invalid names, memory failure, and success.
