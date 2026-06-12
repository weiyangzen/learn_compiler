# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/aeabi_div0.c

## Purpose
Supplies weak ARM EABI division-by-zero hooks.

## Important APIs/Data Structures
Exports weak hidden `__aeabi_idiv0(int)` and `__aeabi_ldiv0(long long)` when `__ARM_EABI__` is defined.

## Control Flow
Default implementations simply return the provided value, allowing applications or environments to override with signal/exception behavior.

## Dependencies
Includes `../int_lib.h`; includes a dummy declaration for pedantic compilation.

## Integration Points
Called by out-of-line ARM division helpers when division by zero is detected.

## Risks
Default behavior may not match an execution environment that expects SIGFPE or trapping.

## Test/Build Signals
Verify weak override behavior and hidden visibility under ARM EABI builds.
