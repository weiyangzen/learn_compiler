# Research: sources/linux/arch/arm/kernel/sys_arm.c

## Purpose
This file hosts ARM-specific syscall wrappers for ABIs whose argument ordering differs from generic Linux conventions.

## Important APIs/data structures
- `sys_arm_fadvise64_64(int fd, int advice, loff_t offset, loff_t len)`.

## Control flow
The wrapper simply reorders arguments into the generic kernel helper `ksys_fadvise64_64(fd, offset, len, advice)`. The point is ABI adaptation, not new behavior.

## Dependencies
- Generic syscall helper layer from `<linux/syscalls.h>`.
- ARM syscall declarations from `<asm/syscalls.h>`.

## Integration points
- Part of the ARM syscall table for the 64-bit-offset `fadvise` variant.

## Risks
- Small but ABI-sensitive; argument ordering must remain exactly correct.

## Test/build signals
- Runtime validation is correct `fadvise64_64` behavior from userspace on ARM.
- There are no explicit diagnostics here; failures would manifest as incorrect syscall semantics.
