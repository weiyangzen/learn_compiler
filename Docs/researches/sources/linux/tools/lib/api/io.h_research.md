# Research: sources/linux/tools/lib/api/io.h

## Purpose
This header implements a lightweight inline buffered reader for file descriptors. It provides character, decimal, hexadecimal, line, delimiter, and optional timeout reads without requiring stdio streams.

## Important APIs/Data Structures
- `struct io`: file descriptor, buffer pointers, buffer length, timeout in milliseconds, and EOF flag.
- Initialization: `io__init()`.
- Buffering/read primitives: `io__fill_buffer()` and `io__get_char()`.
- Parsers: `io__get_hex()` and `io__get_dec()` into `__u64`.
- Dynamic string readers: `io__getdelim()` and `io__getline()`.

## Control Flow
1. `io__init()` binds caller-provided storage to a descriptor and resets state.
2. `io__get_char()` fills the buffer when exhausted, then returns the next character.
3. `io__fill_buffer()` optionally polls for readability with timeout, reads into the buffer, and marks EOF on timeout/error/EOF.
4. Numeric parsers consume consecutive valid digits, returning the first trailing character, `-2` for nonnumeric first character, or `-1` for EOF/error.
5. `io__getdelim()` accumulates chunks into a heap string until delimiter or EOF.

## Dependencies
- Linux `__u64` from `<linux/types.h>`.
- `poll(2)`, `read(2)`, `errno`, allocation, string, and bool support.
- Caller owns the file descriptor and backing read buffer.

## Integration Points
- Used by libapi filesystem helpers for string and boolean reads.
- Header-only inline design lets tools use it without linking an extra object beyond their existing code.

## Risks
- `io__getdelim()` can return an empty allocated string at EOF rather than a distinct EOF status if no data was read and allocation succeeds.
- `io__fill_buffer()` marks EOF on timeout or transient poll/read error, so subsequent reads will not retry.
- Numeric parsers silently wrap values larger than 64 bits.
- `io__getdelim()` frees `*line_out` at entry, so callers must pass an initialized pointer.

## Test/Build Signals
- Compile requires C99 inline support and Linux types.
- Unit tests should cover timeout, partial buffer boundaries, EOF behavior, delimiter reads larger than 128 bytes, invalid numeric starts, and numeric overflow semantics.
