# Research: sources/linux/arch/alpha/lib/ev6-memchr.S

## Purpose
Implements an EV6-optimized `memchr`, scanning memory in aligned quadwords with parallel byte comparison and minimal overread.

## Important APIs/Data Structures
- Exported symbol: `memchr`.
- Key labels: `$last_quad`, `$found_it`, `$first_quad`, `$unrolled_loop`, `$odd_quad_count`, `$final`, `$not_found`.
- Uses `cmpbge` to test eight bytes in parallel.

## Control Flow
The routine bounds the length, materializes an 8-byte repeated search character, and handles the first partial quadword specially. For larger ranges it advances through aligned quadwords, using an unrolled loop to compare eight bytes at a time. Once a matching-byte mask is found, it isolates the first set bit using either `cttz` on EV67 or a fallback bit-search sequence and returns the exact byte address; if no match exists, it returns `NULL`.

## Dependencies
- Linux export support.
- Optional `CONFIG_ALPHA_EV67` path for `cttz`.

## Integration Points
- Selected as the Alpha `memchr` implementation in EV6-targeted builds.
- Used by generic kernel code expecting standard `memchr` semantics.

## Risks
- The implementation is tuned to avoid excess reads, so boundary handling is subtle.
- Different EV67 and fallback bit-search tails increase maintenance burden.

## Test/Build Signals
- Build exports `memchr`.
- Runtime validation is correct match/no-match behavior for short, long, aligned, and unaligned buffers.
