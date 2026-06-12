# Research: sources/linux/tools/testing/selftests/arm64/bti/btitest.h

## Purpose
This header declares BTI trampoline functions and target stubs used by the BTI test driver.

## Important APIs/Data Structures
It declares `call_using_br_x0()`, `call_using_br_x16()`, `call_using_blr()`, and target functions `nohint_func()`, `bti_none_func()`, `bti_c_func()`, `bti_j_func()`, `bti_jc_func()`, and `paciasp_func()`.

## Control Flow
There is no runtime flow in the header. It lets `test.c` call assembly-defined trampolines and stubs with normal C prototypes.

## Dependencies
Definitions are provided by `trampoline.S` and `teststubs.S`.

## Integration Points
The BTI test matrix in `test.c` combines each target function with each trampoline and expected SIGILL outcome.

## Risks
Prototype drift from assembly symbol behavior would be hard for the compiler to detect because all functions are freestanding assembly symbols.

## Test/Build Signals
Link errors identify missing trampoline or stub symbols. Runtime failures identify wrong BTI expectations for a declared symbol.
