# Research: sources/linux/arch/x86/kernel/unwind_guess.c

## Purpose
This file implements a minimal heuristic unwinder that scans stack memory for kernel text addresses when richer unwind metadata is unavailable.

## Important APIs/data structures
- `unwind_get_return_address()`: returns the current stack word after applying `unwind_recover_ret_addr()`.
- `unwind_next_frame()`: linearly scans stack words and stack segments for the next value that looks like a kernel text address.
- `__unwind_start()`: seeds `state->sp` and initial `stack_info`.

## Control flow
- `__unwind_start()` aligns the starting frame pointer, captures stack metadata for the initial stack, and optionally advances once if the first slot is not already a plausible kernel return address.
- `unwind_next_frame()` increments `state->sp` across the current stack looking for a word where `__kernel_text_address()` succeeds.
- When the current stack segment ends, it advances to `info->next_sp`, aligns it, refreshes `stack_info`, and continues scanning until no further stack segment is available.

## Dependencies
- Generic scheduler/task context, ftrace-aware return-address recovery, ptrace/bitops helpers, and stack metadata from `asm/stacktrace.h`/`asm/unwind.h`.

## Integration points
- The file exports the same backend API shape as the frame-pointer and ORC unwinders, allowing architecture code to substitute this backend when only best-effort scanning is possible.
- `unwind_recover_ret_addr()` integration means it still cooperates with ftrace/rethook-style return-address rewriting.

## Risks
- This backend does not have structural frame knowledge, so false positives are possible whenever random stack data resembles a kernel text address.
- It cannot provide a writable return-address pointer and returns `NULL` from `unwind_get_return_address_ptr()`.
- Because it scans raw memory, signal quality depends heavily on stack contents and may degrade under instrumentation or unusual calling conventions.

## Test/build signals
- The implementation is tiny and export-based, so most validation is runtime behavior: whether stack traces are produced at all when better unwinding is unavailable.
- Lack of warning/reporting logic means failures usually appear as truncated or low-fidelity traces rather than explicit errors.
