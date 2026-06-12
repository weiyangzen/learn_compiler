# Research: sources/linux/arch/riscv/include/asm/probes.h

## Purpose
Provides RISC-V execution, task-state, or trap/syscall support definitions for `probes.h`.

## Important APIs/Data Structures
- Callable helpers and entry points include `bool`.
- Key types or ABI containers include `struct pt_regs`, `struct arch_probe_insn`, `struct arch_specific_insn`.
- Notable constants or macros include `_ASM_RISCV_PROBES_H`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `bool` to fold RISC-V policy directly into the call site. Config guards such as `CONFIG_KPROBES` select variants.

## Dependencies
- This file has little or no explicit include surface; it depends mainly on surrounding Kbuild rules or on being included from neighboring architecture code.
- Compile-time behavior is gated by `CONFIG_KPROBES`.

## Integration Points
Integrated with trap entry/exit, syscall dispatch, ptrace, task switching, or probe infrastructure depending on the specific header. These definitions are typically pulled into hot paths rather than wrapped behind a separate library boundary.

## Risks
This file influences hot execution paths such as task state, syscalls, signal handling, probing, or context switching. Small ABI or ordering mistakes can produce crashes that are hard to localize.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_KPROBES` is enabled and the corresponding RISC-V code paths are compiled or exercised.
