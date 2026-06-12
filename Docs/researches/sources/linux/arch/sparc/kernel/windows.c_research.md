# Research: sources/linux/arch/sparc/kernel/windows.c

## Purpose
This file provides C-level helpers for SPARC register-window management: flushing live user windows out of the CPU, synchronizing buffered windows to the user stack, and clearing the per-thread saved-window buffer.

## Important APIs/Data Structures
- Public helpers: `flush_user_windows()`, `synchronize_user_stack()`, and `try_to_clear_window_buffer()`.
- Uses `struct thread_info` fields `uwinmask`, `w_saved`, `rwbuf_stkptrs[]`, and `reg_window[]`.
- Internal helper: `shift_window_buffer()`.

## Control Flow
- `flush_user_windows()` repeatedly executes `save` until `TI_UWINMASK` becomes zero, then restores the windows it consumed.
- `synchronize_user_stack()` flushes hardware windows, then walks buffered windows from newest to oldest and copies each to the recorded user stack pointer if possible.
- On successful copy, `shift_window_buffer()` compacts the in-memory buffer.
- `try_to_clear_window_buffer()` is stricter: any unaligned or failing user-stack destination causes `SIGILL`-driven exit rather than skipping the bad window.

## Dependencies
- Depends on SPARC windowed-register semantics, thread-info layout, and user copy helpers.
- Closely related to assembly overflow/underflow handlers that populate `w_saved` and the saved-window arrays.

## Integration Points
- Signal delivery and sigreturn-style stack rewrites rely on `synchronize_user_stack()` to materialize windows before moving frames.
- Window fault handlers in `wof.S`, `wuf.S`, and `winfixup.S` feed the same thread-info state that this file consumes.

## Risks
- The correctness of stack synchronization depends on preserving window order while compacting the saved buffer.
- `try_to_clear_window_buffer()` kills the task on bad alignment or copy failure, so upstream callers must use it only when strict flush semantics are required.

## Test/Build Signals
- No exported symbols here, but the file is tightly coupled to trap/window assembly and user-copy behavior.
- Direct inline assembly using `TI_UWINMASK` is a strong signal that offset drift would break runtime behavior.

