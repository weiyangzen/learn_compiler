# Research: sources/linux/arch/riscv/include/asm/simd.h

## Purpose
Provides RISC-V execution, task-state, or trap/syscall support definitions for `simd.h`.

## Important APIs/Data Structures
- Callable helpers and entry points include `may_use_simd`.
- Notable constants or macros include `__ASM_SIMD_H`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `may_use_simd` to fold RISC-V policy directly into the call site. Config guards such as `CONFIG_RISCV_ISA_V`, `CONFIG_RISCV_ISA_V_PREEMPTIVE` select variants.

## Dependencies
- Explicit includes: `linux/compiler.h`, `linux/irqflags.h`, `linux/percpu.h`, `linux/preempt.h`, `linux/types.h`, `linux/thread_info.h`, `asm/vector.h`.
- Compile-time behavior is gated by `CONFIG_RISCV_ISA_V`, `CONFIG_RISCV_ISA_V_PREEMPTIVE`.

## Integration Points
Integrated with trap entry/exit, syscall dispatch, ptrace, task switching, or probe infrastructure depending on the specific header. These definitions are typically pulled into hot paths rather than wrapped behind a separate library boundary.

## Risks
This file influences hot execution paths such as task state, syscalls, signal handling, probing, or context switching. Small ABI or ordering mistakes can produce crashes that are hard to localize.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_RISCV_ISA_V`, `CONFIG_RISCV_ISA_V_PREEMPTIVE` is enabled and the corresponding RISC-V code paths are compiled or exercised.
