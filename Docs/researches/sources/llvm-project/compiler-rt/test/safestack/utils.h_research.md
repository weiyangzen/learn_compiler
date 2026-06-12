# Research: sources/llvm-project/compiler-rt/test/safestack/utils.h

## Purpose
This header provides shared helpers for nearby SafeStack tests, concentrating small runtime declarations and utility routines used by the listed test files.

## Important APIs/Data Structures
The file defines macros `UTILS_H`; defines functions `break_optimization`; calls `__volatile__`.

## Control Flow
Control flow is centered on helper definitions `break_optimization` that are invoked by the test harness or by including sources. The file has no standalone `main` in the parsed definitions.

## Dependencies
dependencies are expressed through the compiler-rt lit/CMake harness and platform libc/runtime availability.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the SafeStack runtime. Success is generally a zero exit status unless the RUN line uses `not` or explicit FileCheck patterns.

## Risks
the main risk is silent drift between harness configuration and the runtime/library behavior being asserted

## Test/Build Signals
Build/test signal is compilation and clean process exit through the enclosing lit suite
