# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/UndefinedMemoryManipulationCheck.cpp

## Purpose
Implements diagnostics for `memset`, `memcpy`, and `memmove` applied to non-TriviallyCopyable object types.

## Important APIs/data structures
Defines local matcher `isNotTriviallyCopyable` and uses destination/source bindings `dest` and `src`.

## Control flow
`registerMatchers()` matches non-trivially-copyable destination objects for all three functions and source objects for `memcpy`/`memmove`. `check()` normalizes pointer pointee types and emits source- or destination-specific undefined-behavior diagnostics.

## Dependencies
Uses AST matchers, `CXXRecordDecl::isTriviallyCopyable`, array and pointer type matchers, and function name matching.

## Integration points
Implements the class declared in `UndefinedMemoryManipulationCheck.h`; module registration is outside this listed file set.

## Risks
Incomplete types are treated as trivially copyable to avoid premature warnings, and casts or wrappers around memory functions may evade the direct callee match.

## Test/build signals
Tests should include arrays, pointers, direct objects, incomplete types, each memory function, and both source and destination diagnostics.
