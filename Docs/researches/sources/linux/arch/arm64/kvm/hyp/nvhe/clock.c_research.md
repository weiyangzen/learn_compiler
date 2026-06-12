# Research: sources/linux/arch/arm64/kvm/hyp/nvhe/clock.c

## Purpose
This file implements the nVHE tracing clock used to timestamp hyp remote-trace events from the virtual counter.

## Important APIs/Data Structures
- `struct clock_data` holds a two-bank snapshot of multiplier, shift, epoch nanoseconds, epoch cycles, overflow bound, and the current bank selector.
- Public functions are `trace_clock_update()` and `trace_clock()`.
- Internal helper `__clock_mult_uint128()` handles overflow-safe multiplication.

## Control Flow
- Writers call `trace_clock_update()` with host-supplied conversion parameters; it fills the inactive bank and flips `cur` with release semantics.
- Readers call `trace_clock()`, acquire-load the current bank, read `cntvct`, subtract the stored epoch cycle, convert cycles to nanoseconds with either fast 64-bit math or the 128-bit slow path, then add the epoch nanoseconds.

## Dependencies
- Uses `__arch_counter_get_cntvct()`, `asm/div64.h`, and the declarations in `nvhe/clock.h`.

## Integration Points
- The tracing subsystem calls `__tracing_update_clock()` into this implementation so event timestamps are meaningful in host time.

## Risks
- The reader trusts host-provided conversion parameters; bad inputs can skew timestamps, though not architectural execution.
- The double-buffer scheme avoids reader locking but does not guarantee zero readers on the bank being updated, so ordering assumptions matter.

## Test/Build Signals
- Guarded against obviously invalid updates by rejecting `mult == 0` and `shift >= 64`.
- Functional validation depends on trace timestamp monotonicity and correlation with host time.
