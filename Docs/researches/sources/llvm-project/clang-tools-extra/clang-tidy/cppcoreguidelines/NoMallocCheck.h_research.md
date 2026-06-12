# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/NoMallocCheck.h

## Purpose
Declares the C++ check that discourages manual memory management functions.

## Important APIs/data structures
Stores semicolon-separated `AllocList`, `ReallocList`, and `DeallocList`, gates on C++, and overrides option storage, matcher registration, and diagnostics.

## Control flow
Construction initializes default function lists for `malloc/calloc`, `realloc`, and `free` that the implementation parses when registering matchers.

## Dependencies
Depends on clang-tidy base APIs.

## Integration points
Included by implementation and CppCoreGuidelines module registration.

## Risks
The header file contains a byte-order mark before the license banner in the inspected content; build systems usually tolerate it, but tooling should preserve encoding.

## Test/build signals
Tests should verify configured list parsing and language gating.

## Additional scope note
The three configured name lists make allocation, reallocation, and deallocation separately tunable while keeping the diagnostics in one check class.
