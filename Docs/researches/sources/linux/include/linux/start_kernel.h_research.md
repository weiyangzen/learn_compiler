# Research: sources/linux/include/linux/start_kernel.h

## Purpose
This header declares the kernel's main boot entry function after early architecture setup transfers control to generic initialization.

## Important APIs/Data Structures
The only API is `start_kernel()`, declared as `asmlinkage`, `__init`, and `__noreturn`.

## Control Flow
There is no implementation in this header. It establishes that control enters `start_kernel()` once, that the function resides in init text, and that it does not return to its caller.

## Dependencies
It depends on compiler/linkage attributes from `compiler.h`, `init.h`, and `linkage.h`.

## Integration Points
Architecture boot code includes this declaration before calling the generic kernel initialization sequence.

## Risks
The declaration must match the actual implementation and architecture call ABI. Returning from `start_kernel()` or placing it outside init expectations would violate boot assumptions.

## Test/Build Signals
Signals include successful architecture boot builds, no linkage mismatches for `start_kernel`, and boot tests reaching generic init without returning to early assembly/C entry code.
