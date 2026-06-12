# Research: sources/linux/arch/riscv/include/asm/vdso/processor.h

## Purpose
Defines the RISC-V vDSO-side interface for `processor.h`, where kernel-exported fast paths are shared with userspace stubs.

## Important APIs/Data Structures
- Callable helpers and entry points include `cpu_relax`.
- Notable constants or macros include `__ASM_VDSO_PROCESSOR_H`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `cpu_relax` to fold RISC-V policy directly into the call site.

## Dependencies
- Explicit includes: `asm/barrier.h`, `asm/errata_list.h`, `asm/insn-def.h`.

## Integration Points
Integrated with the RISC-V vDSO build and with userspace fast paths such as time or random-number helpers. The kernel and vDSO images must agree on these definitions exactly.

## Risks
vDSO contracts are brittle because they cross the kernel/userspace boundary without a syscall. Mismatched structures, unsupported instructions, or bad fallback assumptions usually surface as subtle userspace breakage.

## Test/Build Signals
This file is mostly compile-time validated through the RISC-V translation units that include it; runtime coverage depends on whichever subsystem consumes those definitions.
