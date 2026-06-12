# Research: sources/gcc/libstdc++-v3/src/c++98/streambuf.cc

## Purpose
This file implements `__copy_streambufs_eof` for `char` and `wchar_t`, providing an optimized streambuf-to-streambuf copy primitive that also reports whether input ended because of EOF.

## Important APIs/Data Structures
- `__copy_streambufs_eof(basic_streambuf<char>*, basic_streambuf<char>*, bool&)`
- Wide-character counterpart
- `traits_type`, `sgetc`, `snextc`, `underflow`, `sputn`, `sputc`, `egptr`, `gptr`

## Control Flow
The copy loop:
1. Sets `__ineof = true` initially.
2. Reads the current input character with `sgetc`.
3. If the get area has more than one character buffered, bulk-copies with `sputn` and bumps the get pointer by the number actually written.
4. Otherwise copies one character with `sputc`.
5. If output writes short or returns EOF, sets `__ineof = false` and stops.
6. If input reaches EOF naturally, returns with `__ineof` still true.

## Dependencies
- `<streambuf>`

## Integration Points
- Used internally by higher-level stream-copying operations such as `operator<<` between streams/buffers.

## Risks
- Correct distinction between “stopped because input EOF” and “stopped because output failed” is the main semantic contract.
- Buffer pointer arithmetic must stay consistent with streambuf invariants.

## Test/Build Signals
- Strong tests cover full buffered copies, partial writes, empty input, and output-failure scenarios with correct `__ineof` reporting.
