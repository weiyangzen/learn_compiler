# Research: sources/llvm-project/libc/src/__support/wchar/mbrtowc.h

## Purpose
Declares the internal `mbrtowc` conversion function.

## Important APIs/Data Structures
Declares `internal::mbrtowc(wchar_t *, const char *, size_t, mbstate *)` returning `ErrorOr<size_t>`.

## Control Flow
Header-only declaration; implementation is in `mbrtowc.cpp`.

## Dependencies
Depends on size and wchar types, common support, `ErrorOr`, config macros, and `mbstate`.

## Integration Points
Included by public `mbrtowc` wrappers and CMake object target.

## Risks
Callers must pass valid `mbstate *`; the implementation uses it directly.

## Test/Build Signals
Compile linkage with `mbrtowc.cpp` is the main build signal. Runtime tests are described by the implementation report.
