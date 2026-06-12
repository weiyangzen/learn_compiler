# Research: sources/gcc/libsanitizer/tsan/tsan_vector_clock.h

## Purpose
Declares the fixed-size `VectorClock` abstraction used by ThreadSanitizer for epoch tracking.

## Important APIs/Data Structures
- Key types: `VectorClock`.
- Key APIs/symbols: `Get`, `Set`.
- Key macros/constants: `TSAN_VECTOR_CLOCK_H`.

## Control Flow
The header exposes the merge/copy operations and provides inline `Get`/`Set` accessors over the slot-indexed epoch array. The monotonicity check in `Set` is part of the happens-before contract.

## Dependencies
Visible source dependencies: `"tsan_defs.h"`. Important compile/runtime gates: `TSAN_VECTOR_CLOCK_H`.

## Integration Points
It is included by thread lifecycle code, sync metadata, and any other place that must snapshot or merge thread epochs. The alignment annotation is also important for the optional vectorized implementation.

## Risks
Because the type is shared so broadly, even small signature or layout changes ripple through the whole runtime. Misusing `Set` to decrease an epoch would violate the core TSan time model.

## Test/Build Signals
This header’s health is reflected in successful compilation of thread and sync units and in runtime clock-merge correctness.
