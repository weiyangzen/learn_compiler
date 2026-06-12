# Research: sources/gcc/libstdc++-v3/include/c_compatibility/stdbool.h

## Purpose
This file provides a C-compatibility spelling for boolean support in C++.

## Important APIs/Data Structures
In C++11 and later it forwards to `<cstdbool>`. In older C++ modes, if `_GLIBCXX_HAVE_STDBOOL_H` is available, it includes the next system `<stdbool.h>`.

## Control Flow
The header includes `<bits/c++config.h>`, checks the active language level, prefers `<cstdbool>` for C++11+, and otherwise conditionally falls back to `#include_next <stdbool.h>`.

## Dependencies
Its dependencies are `<bits/c++config.h>`, `<cstdbool>`, and conditionally the next system `<stdbool.h>`.

## Integration Points
This wrapper smooths over the transition between pre-C++11 compatibility and native C++ boolean support.

## Risks
Behavior changes across language modes. On older modes the wrapper depends on the host C header existing and behaving as expected, which can vary by platform.

## Test/Build Signals
Compile tests should cover both modern and legacy language modes so the `<cstdbool>` path and the `include_next` fallback are both exercised.
