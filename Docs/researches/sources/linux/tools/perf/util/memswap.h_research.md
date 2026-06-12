# Research: sources/linux/tools/perf/util/memswap.h

## Purpose
`memswap.h` declares in-place endian-swap helpers and a small 64-bit/32-bit view union used by perf data parsing code.

## Important APIs/Data Structures
- `union u64_swap` exposes one `u64` as two `u32` words.
- `mem_bswap_64()` swaps a buffer of 64-bit words.
- `mem_bswap_32()` swaps a buffer of 32-bit words.

## Control Flow
The header has no runtime control flow. Callers pass a writable buffer and byte count to the implementation in `memswap.c`, which swaps each fixed-width word in place.

## Dependencies
- Includes `linux/types.h` for `u64` and `u32`.
- Uses a standard include guard to keep declarations idempotent.

## Integration Points
- Used by perf readers that need endian conversion of recorded metadata or sample payloads.
- The union supports code that needs to swap or reinterpret halves of a 64-bit field.

## Risks
- The API accepts byte size rather than element count, so callers must provide sizes aligned to 4 or 8 bytes.
- No return value reports invalid alignment or remainder bytes.

## Test/Build Signals
- Header users should compile in perf data reader code without pulling extra dependencies.
- Functional tests are in the implementation contract for `memswap.c`.
