# Research: sources/linux/arch/x86/kernel/unwind_frame.c

## Purpose
This file implements the frame-pointer-based x86 kernel stack unwinder, including special handling for entry code, encoded `pt_regs`, ftrace frames, and cross-stack transitions.

## Important APIs/data structures
- `unwind_get_return_address()`, `unwind_get_return_address_ptr()`, `unwind_next_frame()`, `__unwind_start()`: the standard unwinder interface.
- `FRAME_HEADER_SIZE`: minimum frame size for non-`pt_regs` frames.
- Helper predicates `is_last_frame()`, `is_last_aligned_frame()`, `is_last_ftrace_frame()`, `is_last_task_frame()`.
- `decode_frame_pointer()`: decodes architecture-specific encoded `pt_regs` pointers from frame-pointer values.
- `struct unwind_state`: consumed heavily for `bp`, `regs`, `ip`, `stack_info`, `next_bp`, `got_irq`, `error`, and stack-mask state.

## Control flow
- `__unwind_start()` initializes state from a task and optional `pt_regs`, rejects user-mode starting points, computes the initial frame pointer, and handles the special `IP==0` crash case by synthesizing an incomplete frame.
- `update_stack_state()` validates the next frame pointer or encoded regs frame, advances to the correct stack segment with `get_stack_info()`, prevents overlap with the previous frame, and computes the next return address.
- `unwind_next_frame()` stops at user-mode regs or end-of-task-frame patterns, otherwise follows either `state->next_bp`, `regs->bp`, or `*bp` to the next frame and hands it to `update_stack_state()`.
- If unwinding fails on the current task in suspicious contexts, the file emits one-time warnings and optionally dumps stack contents with `unwind_dump()`. It intentionally suppresses noisy warnings for known tricky entry-code and x86_32 cases.

## Dependencies
- Task stack helpers, interrupt/ptrace state, section bounds for entry text, generic stack-info queries, and unwind helpers from `asm/unwind.h`.
- `task_pt_regs()`, `get_frame_pointer()`, `get_stack_info()`, and `unwind_recover_ret_addr()` are key external helpers.

## Integration points
- Exports `unwind_get_return_address()`, `unwind_next_frame()`, and `__unwind_start()` for generic stacktrace consumers.
- The file integrates with frame-pointer conventions produced by entry code, GCC realignment, and ftrace instrumentation.
- It is one of multiple x86 unwinder backends, alongside ORC and guess-based unwinding.

## Risks
- Reliability depends on frame-pointer correctness across assembly entry paths, compiler-generated alignment, and encoded `pt_regs` conventions.
- The code explicitly treats non-current task unwinding as racy; stale or concurrently modified stacks can make traversal fail.
- Several heuristics detect “last frame” layouts; if those layouts change elsewhere, the unwinder can terminate early or mis-parse the tail frame.

## Test/build signals
- Exported symbols imply external stacktrace infrastructure and diagnostics consume this backend.
- Warning paths print detailed bad-frame diagnostics only on current-task failures, which is a useful runtime signal for broken frame metadata.
- x86_32 warning suppression indicates known build/runtime limitations until objtool support exists there.
