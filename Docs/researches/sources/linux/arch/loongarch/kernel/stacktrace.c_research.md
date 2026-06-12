# Research: sources/linux/arch/loongarch/kernel/stacktrace.c

## Purpose
Provides LoongArch stack walking for kernel and user contexts, including a “reliable” kernel walk mode and userspace frame-chain traversal.

## Important APIs/data structures
- `arch_stack_walk()`, `arch_stack_walk_reliable()`, and `arch_stack_walk_user()` are the public architecture hooks.
- `struct unwind_state` drives kernel unwinding.
- `struct stack_frame` is used for userspace frame-chain walking.

## Control flow
- Kernel walks synthesize minimal `pt_regs` when none are supplied, using current frame/return address for the current task or saved FP/RA for another task.
- Both kernel walkers iterate `unwind_start()` / `unwind_next_frame()`, feeding return addresses to the supplied callback until the callback stops or the unwind ends.
- The reliable walker rejects null addresses, callback failures, and unwind errors with `-EINVAL`.
- User walks follow the frame-pointer chain in `regs->regs[22]`, copy each frame atomically from userspace, validate monotonic growth, and emit the saved return address.

## Dependencies
- Generic stacktrace API, LoongArch unwind support, and safe userspace access helpers.
- `process.c` and `traps.c` provide saved register conventions used when synthesizing walk state.

## Integration points
- Used by perf, lockdep, diagnostics, and any generic kernel subsystem that requests architecture stack walking.

## Risks
- Reliable unwind quality depends on unwind metadata correctness; generated code outside `__kernel_text_address()` knowledge can still break it.
- User stack walking is frame-pointer based and intentionally conservative.

## Test/build signals
- Runtime signals include accurate kernel backtraces, successful reliable-stacktrace users, and sensible user callchains in perf or diagnostics.
