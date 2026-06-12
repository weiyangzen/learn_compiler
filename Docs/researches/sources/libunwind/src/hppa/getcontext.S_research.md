# Research: sources/libunwind/src/hppa/getcontext.S

## Purpose
Implements `_Uhppa_getcontext`, a low-level HPPA assembly helper that saves preserved integer and floating-point register state into a Linux `ucontext`-style layout.

## Important APIs/Data Structures
Defines the `SPILL(n)` macro and the symbol `_Uhppa_getcontext`. It relies on offset constants from `offsets.h` that describe the Linux HPPA `ucontext` and `sigcontext` layout.

## Control Flow
The routine stores selected general registers into the target context block at fixed offsets, then streams preserved floating-point registers into the floating-point save area, and returns via `%rp`.

## Dependencies
Depends on `offsets.h` and the Linux HPPA ABI register/context layout.

## Integration Points
Supports local-context capture for the HPPA backend and is the assembly counterpart to higher-level cursor initialization code.

## Risks
Assembly is tightly coupled to exact ABI offsets and preserved-register conventions. Any kernel or libc layout drift would make saved contexts unusable.

## Test/Build Signals
Relevant validation includes round-tripping captured contexts through unwinding or context restore and confirming preserved register contents are correct.
