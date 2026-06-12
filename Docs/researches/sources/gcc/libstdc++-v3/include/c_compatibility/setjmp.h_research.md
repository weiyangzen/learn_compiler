# Research: sources/gcc/libstdc++-v3/include/c_compatibility/setjmp.h

## Purpose
This header keeps the C spelling `<setjmp.h>` available for C++ consumers.

## Important APIs/Data Structures
Under `_GLIBCXX_NAMESPACE_C`, it re-exports `jmp_buf` and `longjmp` from `<csetjmp>`.

## Control Flow
The file includes `<csetjmp>` and conditionally adds `using` declarations into the compatibility namespace.

## Dependencies
Its direct dependency is `<csetjmp>`.

## Integration Points
C++ code including `<setjmp.h>` reaches the standard C++ wrapper through this file.

## Risks
The wrapper is name-only. All control-transfer semantics and associated hazards belong to the underlying setjmp/longjmp implementation.

## Test/Build Signals
Compile tests should confirm that `jmp_buf` and `longjmp` are visible after inclusion. Runtime tests are sensitive because non-local jumps are inherently platform-dependent.
