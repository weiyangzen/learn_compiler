# Research: sources/linux/arch/s390/kernel/unwind_bc.c

## Purpose
- Implements the s390 backchain-based stack unwinder used for kernel stack walking and reliable traceback support.

## Important APIs and Data Structures
- `__unwind_start(struct unwind_state *state, struct task_struct *task, struct pt_regs *regs, unsigned long first_frame)`: initializes unwind state from a task or register snapshot.
- `unwind_next_frame(struct unwind_state *state)`: advances to the previous frame or `pt_regs` frame while validating stack transitions.
- `unwind_get_return_address()`: returns the current instruction pointer only when it lies inside kernel text.
- `struct unwind_state` and `struct stack_info` carry current stack bounds, frame pointer, `pt_regs`, and reliability/error state.

## Control Flow
- Startup rejects user-mode `pt_regs`, identifies an initial stack pointer from `pt_regs`, the current frame, or another task’s saved kernel SP, then validates that SP against `get_stack_info()`.
- `unwind_next_frame()` follows the backchain when present; otherwise it interprets the frame tail as a `pt_regs` block, detects final user/kthread frames, and may switch to another stack type such as IRQ stack.
- The unwinder enforces 8-byte stack alignment, rejects stack-pointer regressions or out-of-stack jumps, and flags any invalid state as `error`.

## Dependencies
- s390 stack frame ABI, `get_stack_info()`, task stack helpers, interrupt stack metadata, and text-address validation helpers.
- Exported symbols are consumed by the generic stacktrace layer in `stacktrace.c`.

## Integration Points
- `stacktrace.c` uses these helpers for both best-effort and reliable kernel unwinds.
- Any subsystem needing raw unwind iteration can use the exported `__unwind_start()`, `unwind_next_frame()`, and `unwind_get_return_address()`.

## Risks
- Unwinding corrupted or partially initialized frames is delicate; false positives/negatives directly affect crash diagnostics and reliability guarantees.
- Cross-stack transitions between task and IRQ stacks depend on exact stack-bound calculations.

## Test/Build Signals
- Runtime signals include accurate stack dumps, successful reliable unwinds in diagnostics, and no false unwind errors on healthy kernel stacks.
- Regressions typically appear as truncated traces or `-EINVAL` from reliable-walk consumers.
