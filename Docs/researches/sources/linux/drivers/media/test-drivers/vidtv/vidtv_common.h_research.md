# Research: sources/linux/drivers/media/test-drivers/vidtv/vidtv_common.h

## Purpose

This header provides common timing constants and bounded buffer-write helpers shared by vidtv transport-stream generation code.

## Important APIs/Data Structures

- `CLOCK_UNIT_90KHZ` and `CLOCK_UNIT_27MHZ` define MPEG timing clock units.
- `VIDTV_SLEEP_USECS` and `VIDTV_MAX_SLEEP_USECS` define mux loop sleep bounds.
- `vidtv_memcpy()` copies into a destination buffer with offset and total-size bounds.
- `vidtv_memset()` fills a destination buffer with offset and total-size bounds.

## Control Flow

- Packet-writing code calls these helpers with an output buffer, current offset, total buffer size, and requested write length.
- Helpers return the number of bytes actually written, allowing callers to advance offsets without overrunning the buffer.
- Mux timing code uses the clock constants to compute PCR and stream timing.

## Dependencies

- Linux integer types.
- Implemented by `vidtv_common.c`.

## Integration Points

- Used by PES, TS, PSI, mux, and encoder-related code to centralize safe writes and timing constants.
- The mux loop uses sleep constants from this header for periodic TS generation.

## Risks

- Callers must honor the returned byte count; assuming the full requested length was written can desynchronize packet offsets after truncation.
- The helpers protect destination bounds, but they do not validate protocol-level packet completeness.

## Test/Build Signals

- Compile signal is successful inclusion across vidtv helpers.
- Runtime signal is absence of buffer overrun while packet writers still produce exactly aligned 188-byte TS packets.
