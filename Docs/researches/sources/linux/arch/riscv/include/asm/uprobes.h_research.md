# Research: sources/linux/arch/riscv/include/asm/uprobes.h

## Purpose
Provides RISC-V execution, task-state, or trap/syscall support definitions for `uprobes.h`.

## Important APIs/Data Structures
- Callable helpers and entry points include `uprobe_breakpoint_handler`, `uprobe_single_step_handler`.
- Key types or ABI containers include `struct arch_uprobe_task`, `struct arch_uprobe`, `struct arch_probe_insn`, `struct pt_regs`.
- Notable constants or macros include `_ASM_RISCV_UPROBES_H`, `MAX_UINSN_BYTES`, `UPROBE_SWBP_INSN`, `UPROBE_SWBP_INSN_SIZE`, `UPROBE_XOL_SLOT_BYTES`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `uprobe_breakpoint_handler`, `uprobe_single_step_handler` to fold RISC-V policy directly into the call site. Config guards such as `CONFIG_RISCV_ISA_C`, `CONFIG_UPROBES` select variants.

## Dependencies
- Explicit includes: `asm/probes.h`, `asm/text-patching.h`, `asm/bug.h`.
- Compile-time behavior is gated by `CONFIG_RISCV_ISA_C`, `CONFIG_UPROBES`.

## Integration Points
Integrated with trap entry/exit, syscall dispatch, ptrace, task switching, or probe infrastructure depending on the specific header. These definitions are typically pulled into hot paths rather than wrapped behind a separate library boundary.

## Risks
This file influences hot execution paths such as task state, syscalls, signal handling, probing, or context switching. Small ABI or ordering mistakes can produce crashes that are hard to localize.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_RISCV_ISA_C`, `CONFIG_UPROBES` is enabled and the corresponding RISC-V code paths are compiled or exercised.
