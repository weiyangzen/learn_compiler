# Research: sources/llvm-project/libc/src/__support/FPUtil/generic/CMakeLists.txt

## Purpose
Declares generic FP algorithm header-library targets used when architecture-specific fast paths are unavailable.

## Important APIs/Data Structures
Defines generic targets `sqrt`, `fma`, `fmod`, `add_sub`, `div`, and related dependencies on FPBits, DyadicFloat, fenv, rounding mode, big integers, and macro support.

## Control Flow
CMake registers each algorithm as a header library with precise dependency edges so public FPUtil facades can depend on generic implementations without pulling unrelated architecture code.

## Dependencies
Depends on LLVM libc's CMake functions such as `add_header_library` and target names from `libc.hdr.*` and `libc.src.__support.*`. Direct include/build references observed here: No direct includes in this file.

## Integration Points
Integrated directly into the LLVM libc build: target names here are consumed by math libraries, generic subdirectory targets, and architecture-specific FPUtil layers.

## Risks
Risk is build graph skew: missing dependencies may pass in aggregate builds but fail for isolated header libraries; wrong flags can disable intended hardware rounding/FMA paths.

## Test/Build Signals
Build signals are CMake configure/generate success, isolated header-library builds, and downstream math target builds that resolve every declared dependency.
