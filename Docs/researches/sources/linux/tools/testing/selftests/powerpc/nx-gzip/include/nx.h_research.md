# Research: sources/linux/tools/testing/selftests/powerpc/nx-gzip/include/nx.h

## Purpose
Provides small common NX constants and alignment helpers shared by NX-GZIP test code.

## Important APIs/Data Structures
Defines function IDs such as `NX_FUNC_COMP_842` and `NX_FUNC_COMP_GZIP`, an `__aligned(x)` attribute macro, and includes boolean support.

## Control Flow
Higher-level code passes `NX_FUNC_COMP_GZIP` into `nx_function_begin()` and uses alignment macros for accelerator-visible request structures.

## Dependencies
Depends only on `<stdbool.h>` and compiler support for `__attribute__((aligned))`.

## Integration Points
Included by NX request, CRB, and test files as the base common header before more detailed structures are used.

## Risks
The header is intentionally minimal; wrong function IDs would make device setup fail or target the wrong accelerator function.

## Test/Build Signals
Compile success and `nx_function_begin(NX_FUNC_COMP_GZIP, ...)` accepting the function ID are the main signals.
