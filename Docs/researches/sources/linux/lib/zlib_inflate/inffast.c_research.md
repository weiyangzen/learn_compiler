# Research: sources/linux/lib/zlib_inflate/inffast.c

## Purpose
`inffast.c` provides the high-throughput literal/length/distance decode loop used by `zlib_inflate()` when enough input and output space are available.

## Important APIs/Data Structures
- Public internal API: `inflate_fast(z_streamp strm, unsigned start)`.
- Uses `struct inflate_state` fields for code tables, bit accumulator, output window, and mode.
- Uses `code` table entries from `inftrees.h` for direct and second-level decode actions.
- `get_unaligned16()` provides endian-independent 16-bit loads when efficient unaligned access is not guaranteed.

## Control Flow
The function copies stream and state fields into locals, establishes conservative `last` and `end` bounds that guarantee six input bytes and 258 output bytes per loop, then repeatedly decodes a literal/length code. Literals are emitted directly; length codes read extra bits, decode distance codes, validate distance, and copy from either the sliding window or already-produced output. It exits on end-of-block, bad code/distance, input/output threshold exhaustion, then backs up unused bytes from the bit accumulator and writes locals back into the stream and state.

## Dependencies
It includes `<linux/zutil.h>`, `inftrees.h`, `inflate.h`, and `inffast.h`. It relies on `CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS` for optimized match copies and optional `INFLATE_STRICT` distance checks.

## Integration Points
`inflate.c` calls `inflate_fast()` from mode `LEN` when `have >= 6` and `left >= 258`. The function preserves `state->mode` as `LEN`, `TYPE`, or `BAD` for the caller to continue the main state machine.

## Risks
The fast path depends on strict entry assumptions; calling it without enough input/output room can read or write past bounds. Overlapping match copies for distances 1 and 2 use pattern replication and must preserve DEFLATE semantics. The unused-bit backup at exit is delicate because over-reading input bytes is intentional.

## Test/Build Signals
Large-buffer decompression should spend most time here, so round-trip tests with fixed and dynamic Huffman blocks exercise it. Boundary tests need distances into the sliding window, distances into current output, repeated-byte patterns, end-of-block exits, and corrupt codes/distances.
