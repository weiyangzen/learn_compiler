# Research: sources/gcc/libgomp/config/linux/ia64/futex.h

## Purpose
This header implements futex wait/wake support for Linux IA-64 using the architecture's direct syscall convention.

## Important APIs/Data Structures
It defines the helper `sys_futex0`, plus `futex_wait`, `futex_wake`, and `cpu_relax`.

## Control Flow
`sys_futex0` marshals arguments into IA-64 syscall registers and executes `break 0x100000`. The wait/wake wrappers retry without `FUTEX_PRIVATE_FLAG` if the first attempt reports `ENOSYS`, and `cpu_relax` issues `hint @pause`.

## Dependencies
It depends on `<sys/syscall.h>`, IA-64 register conventions, and libgomp futex opcode globals.

## Integration Points
This is the IA-64 architecture backend selected by the generic Linux wait infrastructure.

## Risks
The inline assembly is architecture-sensitive and difficult to validate by inspection alone. Any mistake affects all futex-based synchronization on the platform.

## Test/Build Signals
Signals include successful IA-64 builds and correct runtime synchronization both with and without private-futex kernel support.
