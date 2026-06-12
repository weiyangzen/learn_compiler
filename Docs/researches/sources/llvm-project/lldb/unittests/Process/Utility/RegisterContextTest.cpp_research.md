# Research: sources/llvm-project/lldb/unittests/Process/Utility/RegisterContextTest.cpp

## Purpose
This file tests x86 floating-point tag-word conversion helpers.

## Important APIs and Data Structures
Key APIs are `AbridgedToFullTagWord` and `FullToAbridgedTagWord` from `RegisterContext_x86.h`. Data structures include `MMSReg`, `TagWordTestVector`, arrays of synthetic x87 stack register values, status words, full tag words, abridged tag words, and active stack counts.

## Control Flow
`AbridgedToFullTagWord` tests build stack register arrays in logical x87 order for each vector and compare the expanded full tag word. `FullToAbridgedTagWord` loops over the same vectors and checks compression back to the abridged format.

## Dependencies
Dependencies include LLDB x86 register context utilities, LLVM `enumerate` and `formatv`, C++ arrays, and GoogleTest.

## Integration Points
These helpers support x86 FPU register state conversion between FXSAVE abridged tag words and traditional full x87 tag words.

## Risks
Coverage is table-driven but limited to eight handpicked vectors. It relies on specific synthetic `MMSReg` classifications for zero, valid, infinity, and NaN-like values.

## Test/Build Signals
Passing indicates bidirectional x86 tag-word conversion matches the expected vectors and stack-top/status-word interactions.
