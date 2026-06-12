# Research: sources/linux/arch/xtensa/kernel/entry.S

## Purpose
- Holds Xtensa's central low-level control flow for exceptions, interrupts, syscalls, context switches, fast MMU fault paths, tracing hooks, and hibernation resume support.

## Important APIs/Data Structures
- Top-level exception entry points `user_exception`, `kernel_exception`, `debug_exception`, and the common return label `common_exception_return`.
- Fast handlers including `fast_syscall_user`, `fast_syscall_xtensa`, `fast_syscall_spill_registers`, `fast_second_level_miss`, and `fast_store_prohibited`.
- Scheduler and process-switch entry points `_switch_to`, `ret_from_fork`, `ret_from_kernel_thread`, `swsusp_arch_suspend`, and `swsusp_arch_resume`.

## Control Flow
- User and kernel exception entry save only the live architectural state needed for the current ABI, normalize loop and single-step state, then dispatch through `exc_table` to C-level default handlers.
- The return path loops over thread flags, invoking reschedule, notify-resume, signal, breakpoint-restore, and optional TLB-sanity work before restoring user or kernel register windows and executing `rfe` or `rfde`.
- Fast MMU handlers refill second-level TLB mappings or promote writable PTEs in assembly for the common case, but fall back into the slower generic exception paths when invariants fail.
- The syscall path stores the syscall number, optionally runs ptrace/seccomp/audit entry hooks, marshals arguments from Xtensa register slots into the ABI call registers, and reports exit state on return.
- `_switch_to` saves user extra-state, task stack pointers, coprocessor enable state, and stack-protector data before swapping to the next task's stack and restore state; the hibernation helpers save and restore enough state to copy image pages back from the suspend buffer list.

## Dependencies
- Depends on nearly every low-level contract in the Xtensa arch code: `pt_regs` layout, `thread_info` flags, syscall numbering, coprocessor rules, TLB/PTE encodings, trace hooks, and optional hibernation offsets.

## Integration Points
- This is the assembly backbone beneath `ptrace.c`, `process.c`, `irq.c`, `align.S`, `coprocessor.S`, MMU fast paths, perf callchains, and the generic scheduler or signal subsystems.

## Risks
- This file is the highest-risk control-flow surface in the subset. Save/restore ordering, ABI-specific window handling, and exception-return sequencing must remain exact or the architecture stops functioning.
- It also contains multiple fast paths whose correctness depends on subtle shared assumptions with `pgtable.h`, `thread_info.h`, `traps.h`, and tracing or seccomp code.

## Test/Build Signals
- Build signal is successful assembly against all generated offsets and config-dependent hooks.
- Runtime signals are basic architecture viability: working syscalls, interrupts, faults, scheduling, ptrace/seccomp, and suspend/resume return paths.
