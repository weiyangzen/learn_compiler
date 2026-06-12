# Research: sources/linux/tools/testing/selftests/powerpc/math/fpu.h

## Purpose
Declares the FPU test data helper used by floating-point preservation tests.

## Important APIs/Data Structures
Exports `randomise_darray(double *darray, int num)` for filling double arrays with randomized values consumed by assembly comparison routines.

## Control Flow
C tests allocate or define a double array, randomize it through this helper, load the values into FPU registers via assembly, and later compare the registers back against the same data.

## Dependencies
The header has only an include guard and the function prototype. The implementation is supplied elsewhere in the math selftest build.

## Integration Points
Shared by FPU syscall, signal, and preemption tests so they use a consistent data generation contract with `fpu_asm.S`.

## Risks
The prototype assumes callers provide enough `double` slots. A mismatch between the randomized array length and assembly register coverage can produce false corruption reports.

## Test/Build Signals
Build signal is successful linkage of FPU tests that include `fpu.h`. Runtime signal is repeatable random test data consumed without out-of-bounds faults.
