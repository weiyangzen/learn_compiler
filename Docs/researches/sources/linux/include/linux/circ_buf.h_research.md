# Research: sources/linux/include/linux/circ_buf.h

## Purpose
Defines a simple circular byte buffer structure and arithmetic macros for power-of-two ring buffers.

## Important APIs/Data Structures
- `struct circ_buf` contains `char *buf`, `int head`, and `int tail`.
- `CIRC_CNT(head, tail, size)` returns occupied bytes.
- `CIRC_SPACE(head, tail, size)` returns free bytes, leaving one byte empty to distinguish full from empty.
- `CIRC_CNT_TO_END()` and `CIRC_SPACE_TO_END()` return contiguous readable/writable spans before wrapping.

## Control Flow
Producers write up to `CIRC_SPACE*`, advance head, consumers read up to `CIRC_CNT*`, and advance tail. The macros use bit masking, so `size` must be a power of two.

## Dependencies
Standalone header with basic C struct/macro usage.

## Integration Points
Used by character drivers, tty-like buffers, tracing, and other low-level ring-buffer users needing lightweight arithmetic without owning synchronization policy.

## Risks
No locking or memory barriers are provided; concurrent users must add their own synchronization. Non-power-of-two sizes produce wrong masks. Full capacity is `size - 1`, not `size`.

## Test/Build Signals
Build signals are minimal. Behavioral tests should cover empty, one-byte-less-than-full, wrap-around, contiguous-to-end calculations, and producer/consumer synchronization in users.
