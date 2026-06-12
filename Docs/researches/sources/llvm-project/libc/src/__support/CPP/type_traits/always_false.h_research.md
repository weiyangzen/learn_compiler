# Research: sources/llvm-project/libc/src/__support/CPP/type_traits/always_false.h

## Purpose
Provides a dependent false value for templates.

## Important APIs/Data Structures
Variable template `always_false<...>`.

## Control Flow
No runtime flow; remains false while depending on template parameters.

## Dependencies
Depends on libc inline variable macro.

## Integration Points
Used in dependent `static_assert` branches.

## Risks
None beyond ensuring it remains dependent.

## Test/Build Signals
Compile-time tests in templates that should fail only when instantiated.
