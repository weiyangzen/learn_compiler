# Research: sources/linux/arch/arm64/include/asm/thread_info.h

## Purpose
This header defines the low-level per-task `thread_info` layout for arm64 along with the architecture’s thread flags and default initialization state.

## Important APIs/data structures
The central type is `struct thread_info`, containing low-level flags, optional saved `ttbr0`, packed preemption state, optional shadow call stack pointers, optional MPAM state, and the current CPU number. Important helpers/macros include `thread_saved_pc()`, `thread_saved_sp()`, `thread_saved_fp()`, `arch_setup_new_exec`, the full set of `TIF_*` and `_TIF_*` flags, `_TIF_SYSCALL_WORK`, `INIT_SCS`, and `INIT_THREAD_INFO(tsk)`.

## Control flow
There is no runtime logic beyond accessor macros, but the layout is carefully arranged so entry code can reach it quickly. The preemption-count union is designed to support the manipulation pattern used in `asm/preempt.h`. Thread-flag definitions drive many other control paths such as syscall tracing, single-step, compat mode, SVE/SME inheritance, lazy MMU barriers, and tagged-address enablement.

## Dependencies
It depends on `asm/memory.h`, `asm/stack_pointer.h`, `asm/types.h`, and on configuration symbols for PAN, shadow call stack, and MPAM.

## Integration points
Entry/exit assembly, preemption, syscall tracing, signal delivery, vector-state management, lazy MMU mode, and scheduler code all depend on these flags and layout. `asm/preempt.h` directly manipulates the packed preemption fields here.

## Risks
`thread_info` is an assembly-visible layout contract. Changing field order or semantics breaks entry code, preemption handling, or thread-flag checks across the architecture. The large number of `TIF_*` bits also means semantic drift can cause subtle control-flow bugs without compile-time failure.

## Test/build signals
Validation comes from correct scheduler and entry behavior across many configurations. `INIT_THREAD_INFO` and `INIT_SCS` encode expected initial conditions, but there are no active assertions in the header.
