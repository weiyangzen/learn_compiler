# Research: sources/linux/include/linux/ring_buffer_types.h

## Purpose
This header defines low-level ring-buffer layout constants shared by tracing ring-buffer internals, especially timestamp-delta encoding limits, event alignment, and the per-page data header.

## Important APIs/data structures
Constants include `TS_SHIFT`, `TS_MASK`, `TS_DELTA_TEST`, `BUF_PAGE_HDR_SIZE`, `RB_EVNT_HDR_SIZE`, `RB_ALIGNMENT`, `RB_MAX_SMALL_DATA`, `RB_EVNT_MIN_SIZE`, `RB_FORCE_8BYTE_ALIGNMENT`, `RB_ARCH_ALIGNMENT`, and `RB_ALIGN_DATA`. `test_time_stamp()` detects deltas too large for the 27-bit inline field. `struct buffer_data_page` stores a page timestamp, local commit counter, and aligned event data array.

## Control flow
There is minimal inline logic: `test_time_stamp(delta)` checks whether a timestamp delta needs an extended timestamp event. Ring-buffer implementation code uses the constants to lay out records and pages.

## Dependencies
The header includes `<asm/local.h>` for `local_t`. It assumes `struct ring_buffer_event` and `RINGBUF_TYPE_DATA_TYPE_LEN_MAX` are visible where header-order requires the size macros.

## Integration points
It integrates tracing ring-buffer implementation with architecture alignment capabilities and page/event layout used by `ring_buffer.h` consumers.

## Risks
Layout constants are ABI-sensitive for in-kernel ring-buffer parsing and mmap readers. Misaligned data can break architectures requiring aligned 64-bit access. Timestamp-mask changes must be coordinated with event encoding.

## Test/build signals
Build signals include ring-buffer internals compiling with architecture local counters. Runtime signals include correct timestamp extension generation, aligned event payloads, valid page commit accounting, and successful trace mmap parsing.
