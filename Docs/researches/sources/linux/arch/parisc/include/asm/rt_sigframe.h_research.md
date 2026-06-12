# Research: sources/linux/arch/parisc/include/asm/rt_sigframe.h

## Purpose
Defines the PARISC real-time signal frame layout placed on user stacks during signal delivery.

## Important APIs/Data Structures
Named structures: `struct rt_sigframe`, `struct siginfo`, `struct ucontext`. Important macros/constants: `SIGFRAME`, `FUNCTIONCALLFRAME`, `PARISC_RT_SIGFRAME_SIZE`.

## Control Flow
No algorithmic flow; signal setup and `sigreturn` logic must agree on the exact size and placement of the trampoline, `siginfo`, and `ucontext` data.

## Dependencies
Dependencies are intentionally minimal and mostly come from whichever source file includes this header.

## Integration Points
Consumed by signal delivery code and by userspace ABI expectations around `rt_sigreturn`.

## Risks
This is strict ABI surface. Wrong sizing or padding will break signal handling in userspace immediately.

## Test/Build Signals
Signals are successful signal-delivery/return tests and compat with existing binaries.
