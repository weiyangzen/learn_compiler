# Research: sources/linux/drivers/media/test-drivers/vidtv/vidtv_common.c

## Purpose

This file implements bounded `memcpy` and `memset` helpers for vidtv packet writers. They prevent writes past caller-supplied destination-buffer sizes while returning the actual number of bytes written.

## Important APIs/Data Structures

- `vidtv_memcpy()` takes destination pointer, offset, destination size, source pointer, and requested length.
- `vidtv_memset()` takes destination pointer, offset, destination size, fill byte, and requested length.
- Both functions emit ratelimited warnings when the requested write would overflow.

## Control Flow

- If the requested offset is already beyond the buffer, the helpers warn and return zero.
- If the requested write extends beyond the buffer, they truncate the copy/fill length to the remaining capacity.
- They perform the actual `memcpy()`/`memset()` and return the number of bytes written.

## Dependencies

- Linux string, printk/ratelimit, and integer APIs.
- Declarations from `vidtv_common.h`.

## Integration Points

- Used heavily by PES, TS, PSI, and mux packet-building code to write protocol structures into the mux buffer.
- The returned byte counts feed packet offset accounting throughout vidtv.

## Risks

- Silent truncation after a warning can produce malformed TS/PSI/PES packets; callers need higher-level validation for alignment and completeness.
- These helpers do not check source-buffer validity, only destination capacity.
- Offset arithmetic depends on `size_t` inputs; callers converting from protocol `u32` offsets should avoid overflow before calling.

## Test/Build Signals

- Build signal is linkage into the bridge module for all packet writers.
- Runtime signal is ratelimited overflow warnings only under deliberately undersized buffers, with normal mux output aligned to `TS_PACKET_LEN`.
