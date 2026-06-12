# Research: sources/linux/arch/arm/kernel/entry-common.S

## Purpose
Implements ARM syscall entry/return handling, slow/fast user return paths, fork return, ABI dispatch, and syscall wrapper glue shared across ARM entry code.

## Important APIs/Data Structures
Key labels include `ret_fast_syscall`, `ret_to_user`, `ret_from_fork`, `vector_swi`, `__sys_trace*`, and wrapper symbols such as `sys_sigreturn_wrapper` and `sys_mmap2`. Uses thread-info fields like `TI_FLAGS` and `TI_ABI_SYSCALL`, plus restore/save macros from `entry-header.S`.

## Control Flow
`vector_swi` builds a `pt_regs` frame, extracts the syscall number according to OABI/EABI/Thumb rules, enables trace/context hooks, then dispatches through the syscall tables included from `calls-*.S`. On return, fast or slow paths inspect pending work flags, optionally run tracing or rseq handling, and restore user registers. `ret_from_fork` finishes scheduler handoff and rejoins the slow syscall exit path.

## Dependencies
Depends on assembler support macros, syscall-number headers, optional ftrace/context-tracking/rseq features, and generated register offsets.

## Integration Points
This file is the core user-kernel syscall boundary for ARM, linking hardware SWI entry with C syscall implementations and task-work delivery.

## Risks
ABI dispatch and register-save conventions are easy to get wrong and affect every syscall. Configuration-specific fast paths mean subtle bugs can appear only with tracing, OABI compatibility, or branch-history hardening enabled.

## Test/Build Signals
Correct syscall execution, restart handling, signal-return wrappers, and pending-work delivery are runtime validation signals. Successful assembly requires matching offset definitions and syscall tables.
