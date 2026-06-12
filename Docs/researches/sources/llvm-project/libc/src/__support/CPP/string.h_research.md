# Research: sources/llvm-project/libc/src/__support/CPP/string.h

## Purpose
Implements a small dynamically allocated string class for libc support code.

## Important APIs/Data Structures
`cpp::string` supports constructors from strings, string_view, C strings, fill char; copy/move assignment; `reserve`, `resize`, concatenation, comparisons via `string_view`, `operator+`, and integer `to_string` overloads.

## Control Flow
The class manages a null-terminated heap buffer with amortized `realloc` growth, copies data with inline memory helpers, and traps on allocation failure.

## Dependencies
Depends on malloc/free/realloc proxies, `string_view`, integer-to-string support, memory utils, string utils, config, and `<stddef.h>`.

## Integration Points
Used by support code needing owned strings without hosted `std::string`.

## Risks
Allocation failure traps instead of returning an error. Move assignment does not free an existing buffer before taking ownership, so callers should avoid assigning over live owned data unless this behavior is acceptable in context. Floating `to_string` is not implemented.

## Test/Build Signals
CMake target `string`; tests should cover allocation growth, move/copy behavior, concatenation, comparisons, and integer conversion.
