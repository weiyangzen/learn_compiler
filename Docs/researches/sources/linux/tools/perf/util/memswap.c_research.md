# Research: sources/linux/tools/perf/util/memswap.c

## Purpose
`memswap.c` provides in-place byte-order swapping helpers for contiguous arrays of 32-bit or 64-bit words. Perf uses these routines when reading data recorded with a different endianness from the analysis host.

## Important APIs/Data Structures
- `mem_bswap_32()` treats the buffer as `u32[]` and applies `bswap_32()` to each word.
- `mem_bswap_64()` treats the buffer as `u64[]` and applies `bswap_64()` to each word.

## Control Flow
Both functions cast the source pointer to the target word type and loop while `byte_size > 0`. Each iteration swaps the current word, subtracts the word size from `byte_size`, and advances the typed pointer.

## Dependencies
- Uses libc `<byteswap.h>` for byte-swap intrinsics.
- Uses Linux fixed-width integer types through `linux/types.h`.
- Public declarations come from `memswap.h`.

## Integration Points
- Supports perf data-file parsing paths that need endian conversion for arrays or structured fields.
- `union u64_swap` in the header gives related code a way to inspect a 64-bit value as two 32-bit halves.

## Risks
- The functions assume `byte_size` is a multiple of the word size. If not, the loop still swaps one full word for the final positive remainder.
- The pointer is cast directly to `u32 *` or `u64 *`, so callers must provide suitably aligned and writable memory on platforms that require alignment.
- The operation is destructive and has no const-safe variant.

## Test/Build Signals
- Tests should cover known 32-bit and 64-bit patterns, multiple elements, zero length, and cross-endian perf data fixtures.
- Sanitizer or architecture tests should catch misaligned caller misuse if relevant.
