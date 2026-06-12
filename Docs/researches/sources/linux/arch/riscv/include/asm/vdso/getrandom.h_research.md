# Research: sources/linux/arch/riscv/include/asm/vdso/getrandom.h

## Purpose
Defines the RISC-V vDSO-side interface for `getrandom.h`, where kernel-exported fast paths are shared with userspace stubs.

## Important APIs/Data Structures
- Callable helpers and entry points include `getrandom_syscall`.
- Notable constants or macros include `__ASM_VDSO_GETRANDOM_H`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `getrandom_syscall` to fold RISC-V policy directly into the call site.

## Dependencies
- Explicit includes: `asm/unistd.h`.

## Integration Points
Integrated with the RISC-V vDSO build and with userspace fast paths such as time or random-number helpers. The kernel and vDSO images must agree on these definitions exactly.

## Risks
vDSO contracts are brittle because they cross the kernel/userspace boundary without a syscall. Mismatched structures, unsupported instructions, or bad fallback assumptions usually surface as subtle userspace breakage.

## Test/Build Signals
This file is mostly compile-time validated through the RISC-V translation units that include it; runtime coverage depends on whichever subsystem consumes those definitions.
