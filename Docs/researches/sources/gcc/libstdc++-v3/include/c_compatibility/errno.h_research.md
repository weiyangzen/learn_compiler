# Research: sources/gcc/libstdc++-v3/include/c_compatibility/errno.h

## Purpose
This compatibility header preserves the C header name `<errno.h>` for C++ code.

## Important APIs/Data Structures
It introduces no local declarations. The effective API is whatever `<cerrno>` exposes, especially the `errno` macro and related constants.

## Control Flow
The file is a simple include guard plus `#include <cerrno>`.

## Dependencies
Its only direct dependency is `<cerrno>`.

## Integration Points
C++ code that uses the C header spelling is redirected into libstdc++'s C++ wrapper layer through this file.

## Risks
All semantics are delegated to `<cerrno>` and the host C library. This file does not normalize any platform differences itself.

## Test/Build Signals
Build success requires `<cerrno>` to be available. A basic compile test should confirm `<errno.h>` still exposes the expected macro/constants in C++ mode.
