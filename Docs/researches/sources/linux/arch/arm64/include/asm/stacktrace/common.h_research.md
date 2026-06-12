# Research: sources/linux/arch/arm64/include/asm/stacktrace/common.h

## Purpose
This header provides the core stack-unwinding state machine shared by arm64 stacktrace implementations, independent of the exact stack sources.

## Important APIs/data structures
The core data structures are `struct stack_info` and `struct unwind_state`. Key helpers are `stackinfo_get_unknown()`, `stackinfo_on_stack()`, `unwind_init_common()`, `unwind_find_stack()`, `unwind_consume_stack()`, and `unwind_next_frame_record()`.

## Control flow
The unwinder searches the current stack and then any auxiliary stack list to find one that entirely contains the object being consumed. Once a frame record is consumed, `unwind_consume_stack()` invalidates the old stack region in place and moves `state->stack.low` upward so future steps cannot walk backward. `unwind_next_frame_record()` rejects unaligned frame pointers, verifies containment of `struct frame_record`, updates stack consumption state, and then reads the next FP/LR pair with `READ_ONCE()`.

## Dependencies
It depends on `linux/types.h` and on `struct frame_record` from `asm/stacktrace/frame.h`, which consumers typically include before using the helpers.

## Integration points
`asm/stacktrace.h` and `asm/stacktrace/nvhe.h` initialize `unwind_state` and provide the stack lists; architecture-specific unwinder implementations then iterate using these shared helpers.

## Risks
This code encodes important unwinder invariants. The one-way stack transition model is deliberate because arm64 can nest stacks in multiple valid orders but must never unwind back into an already-consumed lower stack. Any mistake here can cause infinite loops, frame duplication, or invalid memory access while unwinding crash paths.

## Test/build signals
Validation comes from stacktrace correctness across nested stacks and unusual contexts. The functions return `-EINVAL` on bad alignment or missing stack containment, so unwinder callers can detect failure rather than walk garbage.
