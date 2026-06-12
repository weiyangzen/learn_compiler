# Research: sources/gcc/libgomp/config/linux/mips/futex.h

## Purpose
This header provides MIPS-specific futex syscall wrappers for libgomp.

## Important APIs/Data Structures
The key helpers are `sys_futex0`, `futex_wait`, `futex_wake`, and `cpu_relax`. It also defines `FUTEX_WAIT` and `FUTEX_WAKE` locally if needed.

## Control Flow
`sys_futex0` loads syscall arguments into the conventional MIPS registers and executes `syscall`; the wait and wake wrappers simply call it with the appropriate operation code. Unlike the generic Linux wrapper, there is no private-futex fallback logic here.

## Dependencies
It depends on `<sys/syscall.h>`, MIPS inline assembly conventions, and an available futex syscall number.

## Integration Points
This is the MIPS architecture backend used by Linux wait/barrier/lock code in libgomp.

## Risks
Because there is no `ENOSYS` retry path, kernel compatibility behavior differs from other Linux futex backends. Assembly-level ABI mismatches would break synchronization broadly.

## Test/Build Signals
Signals include successful MIPS builds and correct wake/wait behavior through barriers and locks on kernels that provide the futex syscall.
