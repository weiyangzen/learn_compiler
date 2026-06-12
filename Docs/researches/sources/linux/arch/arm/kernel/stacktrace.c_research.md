# Research: sources/linux/arch/arm/kernel/stacktrace.c

## Purpose
This file provides the ARM stackframe unwinder used for kernel stack walking, especially when frame-pointer unwinding is active.

## Important APIs/data structures
- `unwind_frame(struct stackframe *frame)`.
- `walk_stackframe(struct stackframe *frame, bool (*fn)(void *, unsigned long), void *data)`.
- `arch_stack_walk(...)`.
- Internal helpers: `frame_pointer_check()`, `start_stack_trace()`.
- External symbol awareness: `call_with_stack` and `call_with_stack_end`.

## Control flow
`frame_pointer_check()` validates that a frame pointer progresses upward within the current stack bounds, except when the current PC lies inside `call_with_stack()`, where FP/SP can intentionally span different stacks.

`unwind_frame()` handles exception-frame PCs specially by decoding a `pt_regs` frame on the stack, otherwise reloads saved FP/SP/PC according to GCC or Clang frame layouts. It also resolves kretprobe trampoline PCs and marks frames in exception-entry text so the next iteration knows to decode a saved exception frame.

`walk_stackframe()` repeatedly invokes a consumer callback on each PC until the callback stops or unwinding fails. `arch_stack_walk()` seeds an initial frame from explicit regs, another task’s saved state on UP builds, or the current task’s builtin frame state.

## Dependencies
- ARM stackframe definitions from `<asm/stacktrace.h>`.
- Trap/entry-text classification from `<asm/traps.h>`.
- Kretprobe helpers and scheduler task state.

## Integration points
- Shared backend for perf callchains, `return_address()`, debugging dumps, and generic stacktrace interfaces.
- Aware of stack switching performed by reboot helper `call_with_stack()`.

## Risks
- Unwinding correctness depends on compiler frame layout assumptions and config combinations.
- Cross-task unwinding is intentionally disabled on SMP in the generic stack-walk entry to avoid racing a running task.
- Exception-frame detection is subtle and can misclassify frames if entry-text assumptions drift.

## Test/build signals
- Config sensitivity includes `CONFIG_FRAME_POINTER`, `CONFIG_ARM_UNWIND`, `CONFIG_CC_IS_CLANG`, `CONFIG_KRETPROBES`, and `CONFIG_STACKTRACE`.
- Runtime validation is the quality of stack traces across normal, exception, and kretprobe-instrumented paths.
