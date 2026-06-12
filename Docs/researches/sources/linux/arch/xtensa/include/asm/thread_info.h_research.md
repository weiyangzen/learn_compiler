# Research: sources/linux/arch/xtensa/include/asm/thread_info.h

## Purpose
- Defines Xtensa's low-level per-thread state block that lives with the kernel stack and is accessed directly from entry assembly.

## Important APIs/Data Structures
- `struct thread_info` fields for task pointer, flags, CPU/preempt state, optional exclusive-access bookkeeping, coprocessor ownership, and saved user/coprocessor extra registers.
- Helpers `INIT_THREAD_INFO()` and `current_thread_info()` plus the assembly macro `GET_THREAD_INFO`.
- Thread-flag bit assignments such as `TIF_NEED_RESCHED`, `TIF_SINGLESTEP`, `TIF_SECCOMP`, and the `_TIF_WORK_MASK` aggregate.

## Control Flow
- The `current_thread_info()` implementation derives the base of the stack-aligned thread-info block from `a1`, matching how exception entry locates it in assembly.
- Thread flags are arranged specifically for return-to-user and syscall-exit logic in `entry.S`.

## Dependencies
- Depends on `asm/processor.h` for coprocessor and type definitions and on `asm/kmem_layout.h` for stack geometry.

## Integration Points
- Directly shared with `entry.S`, `process.c`, `ptrace.c`, coprocessor management, and generic scheduler/preemption logic.
- Its layout is exported into assembly constants by `asm-offsets.c`.

## Risks
- This structure is explicitly called out as assembly-sensitive; any layout change without coordinated offset regeneration breaks exception entry or context switching.
- Thread-flag numbering must remain aligned with the bit tests in the return-to-user loop.

## Test/Build Signals
- Build signal is successful `asm-offsets.c` generation and no mismatch between C and assembly consumers.
- Runtime signals are correct reschedule, seccomp, single-step, and signal-notification handling on exception return.
