# Research: sources/linux/arch/arm/kernel/perf_callchain.c

## Purpose
This file supplies ARM perf callchain collection for both user and kernel stacks.

## Important APIs/data structures
- `perf_callchain_user(struct perf_callchain_entry_ctx *entry, struct pt_regs *regs)`.
- `perf_callchain_kernel(struct perf_callchain_entry_ctx *entry, struct pt_regs *regs)`.
- `user_backtrace()`: reads one user frame tail and advances.
- `callchain_trace()`: callback used while unwinding kernel frames.
- `struct frame_tail`: compact representation of the saved user frame pointer chain.

## Control flow
User callchain collection stores the current PC, checks that a userspace `mm` exists, seeds the walk from `regs->ARM_fp - 1`, and repeatedly calls `user_backtrace()` until the entry buffer fills, the frame pointer becomes misaligned, or the chain stops progressing upward. `user_backtrace()` uses inatomic copy-from-user under pagefault disable and records the saved LR for each frame.

Kernel callchain collection builds a `struct stackframe` from current register state using `arm_get_current_stackframe()` and walks frames through `walk_stackframe()`, storing each PC through `callchain_trace()`.

## Dependencies
- Perf event core from `<linux/perf_event.h>`.
- User access helpers from `<linux/uaccess.h>`.
- ARM stack unwinding support from `<asm/stacktrace.h>`.

## Integration points
- Invoked by perf sampling paths when callchain capture is requested.
- Relies on common ARM unwinder behavior from `stacktrace.c`.

## Risks
- User backtrace quality depends on valid frame-pointer-based userspace stacks.
- Incomplete or malformed frame chains simply truncate samples.
- Kernel collection inherits whatever limitations the active ARM unwinder has.

## Test/build signals
- Runtime signal is perf callchain quality on ARM, especially for frame-pointer-enabled workloads.
- Failures generally show up as shallow or broken stacks rather than explicit kernel warnings.
