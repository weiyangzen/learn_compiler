# Research: sources/gcc/libgfortran/io/fbuf.c

## Purpose
Implements the formatting buffer used by libgfortran formatted I/O to support tabbing, partial record buffering, and efficient read/write staging on non-seekable devices.

## Important APIs and Data Structures
- `struct fbuf` from `fbuf.h`: owns buffer pointer, capacity, active bytes, and current position.
- Lifecycle helpers: `fbuf_init`, `fbuf_destroy`.
- Position/space helpers: `fbuf_reset`, `fbuf_alloc`, `fbuf_seek`.
- I/O helpers: `fbuf_flush`, `fbuf_flush_list`, `fbuf_read`, `fbuf_getc_refill`.
- Optional `fbuf_debug` tracing hook.

## Control Flow
The buffer starts empty and grows geometrically when `fbuf_alloc` needs more capacity. Writes accumulate until a flush, at which point bytes up to the current position are written physically and any unread/unflushed suffix is memmoved to the front. `fbuf_reset` flushes and computes any seek adjustment needed when buffered reads consumed too far ahead. Read paths use `fbuf_read` to ensure enough bytes are staged and `fbuf_getc_refill` as the slow path for `fbuf_getc`. `fbuf_flush_list` only triggers once list-directed output exceeds a large threshold.

## Dependencies
- `io.h`, `fbuf.h`, `unix.h`, and `<string.h>`.
- Stream primitives such as `sread`, `swrite`, and unit mode flags.

## Integration Points
The buffer is used by higher-level formatted statement logic, especially edit descriptors that move backward within a record (`T`, `TL`, `TR`) or nonadvancing I/O that leaves partially consumed records buffered.

## Risks
- Buffer salvage via `memmove` depends on `act` and `pos` staying consistent across read/write modes.
- `fbuf_seek` only permits movement within the buffered region; higher-level code must coordinate physical seeks correctly.
- Large list-directed output behavior changes abruptly once the threshold is crossed.

## Test/Build Signals
Good signals include formatted tabbing, nonadvancing I/O, read-ahead then reset, list-directed flush thresholds, and interaction with physical seeks after buffered reads. Debug builds can also validate invariant tracking through `fbuf_debug`.
