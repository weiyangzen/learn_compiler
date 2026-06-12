# Research: sources/linux/kernel/unwind/user.c

## Purpose

`user.c` provides the generic user-space stack unwinder. It walks user frames from the current task registers and records instruction pointers into a caller-provided stacktrace buffer.

## Important APIs/Data Structures

- `unwind_user()` is the exported entry point in this file.
- `struct unwind_user_state` tracks current IP, SP, FP, word size, available unwind methods, current method, and completion state.
- `struct unwind_user_frame` describes CFA, return-address, and frame-pointer offsets.
- `get_user_word()` reads native or compat-sized words from user stack memory.

## Control Flow

`unwind_user()` initializes the output count, rejects zero-sized output, returns success with no frames for kernel threads, then iterates frames. `unwind_user_start()` initializes state from `task_pt_regs(current)`, enables frame-pointer unwinding when configured, records register IP/SP/FP and user word size, and rejects non-user contexts.

Each iteration records the current IP, then `unwind_user_next()` tries available methods. Frame-pointer unwinding computes the canonical frame address from SP or FP plus architecture-provided offsets, validates stack growth and alignment, reads return address and optional next frame pointer from user memory, and updates state. Failure marks the state done.

## Dependencies

The file depends on architecture macros/functions for frame layout, function-start detection, frame pointer, user stack pointer, instruction pointer, and word size. It also depends on `get_user()`, current task registers, and scheduler task-stack helpers.

## Integration Points

`deferred.c` calls `unwind_user()` when deferred requests reach faultable task-work context. Any direct caller can provide a `struct unwind_stacktrace` buffer and maximum count to collect user return addresses.

## Risks

The generic implementation currently only uses frame-pointer unwinding when `CONFIG_HAVE_UNWIND_USER_FP` is available. User memory faults, invalid alignment, wrong stack direction, missing word size, or non-user contexts stop unwinding. Compat word-size handling must match architecture register state.

## Test/Build Signals

Build coverage should include architectures with and without frame-pointer user unwind support and compat support. Runtime checks include unwinding from normal user tasks, function-entry top frames, invalid user stack memory, zero `max_entries`, and kernel-thread callers.
