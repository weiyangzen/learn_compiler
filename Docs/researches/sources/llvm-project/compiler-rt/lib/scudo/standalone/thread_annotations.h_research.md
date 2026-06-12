# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/thread_annotations.h

## Purpose
This header defines Scudo's portability layer for Clang thread-safety annotations, allowing lock contracts to be expressed in headers while compiling to no-ops on non-Clang compilers.

## Important APIs/Data Structures
The header defines `THREAD_ANNOTATION_ATTRIBUTE_` and annotation macros such as `CAPABILITY`, `SCOPED_CAPABILITY`, `GUARDED_BY`, `PT_GUARDED_BY`, `ACQUIRED_BEFORE`, `ACQUIRED_AFTER`, `REQUIRES`, `REQUIRES_SHARED`, `ACQUIRE`, `ACQUIRE_SHARED`, `RELEASE`, `RELEASE_SHARED`, `TRY_ACQUIRE`, `TRY_ACQUIRE_SHARED`, `EXCLUDES`, `ASSERT_CAPABILITY`, `ASSERT_SHARED_CAPABILITY`, `RETURN_CAPABILITY`, and `NO_THREAD_SAFETY_ANALYSIS`.

## Control Flow
Preprocessor logic checks `defined(__clang__)`. Under Clang, macros expand to `__attribute__((...))`; otherwise they expand to nothing. Include guards prevent duplicate definitions.

## Dependencies
The file has no external includes. It depends only on compiler support for Clang-style attributes when available.

## Integration Points
Mutexes, TSD accessors, and allocator internals use these macros to describe lock ownership and suppress analysis in places where runtime checks replace static proof. Listed tests such as `combined_test.cpp`, `primary_test.cpp`, and `tsd_test.cpp` use `NO_THREAD_SAFETY_ANALYSIS` on helpers that deliberately bypass static lock reasoning.

## Risks
On non-Clang compilers, annotations vanish and static lock checking is unavailable. Overuse of `NO_THREAD_SAFETY_ANALYSIS` can hide real contract violations. Macro names must remain stable because they are used throughout Scudo headers.

## Test/Build Signals
Successful compilation under Clang provides thread-safety analysis metadata; successful compilation under other compilers confirms no-op portability. There is no direct runtime behavior in this header.
