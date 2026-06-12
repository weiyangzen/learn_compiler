# Research: sources/gcc/libstdc++-v3/include/c_compatibility/float.h

## Purpose
This header preserves the C spelling `<float.h>` for C++ code by forwarding to `<cfloat>`.

## Important APIs/Data Structures
It declares nothing locally. The relevant surface is the floating-point limit macros provided by `<cfloat>`.

## Control Flow
The file is only an include guard plus `#include <cfloat>`.

## Dependencies
Its direct dependency is `<cfloat>`.

## Integration Points
Any source that includes `<float.h>` in C++ mode reaches the C++ wrapper through this file.

## Risks
Platform floating-point macro differences are inherited unchanged from the underlying compiler and C library.

## Test/Build Signals
Compile tests should ensure the expected limit macros remain visible after including `<float.h>`.
