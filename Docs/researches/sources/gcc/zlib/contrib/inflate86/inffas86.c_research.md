# Research: sources/gcc/zlib/contrib/inflate86/inffas86.c

## Purpose
This file is a C wrapper that prepares local state and dispatches into hand-written x86 or AMD64 inline assembly implementing zlib's `inflate_fast()` hot path.

## Important APIs/Data Structures
- Public function: `void inflate_fast(z_streamp strm, unsigned start)`.
- Local activation-record struct `inffast_ar` mirrors the register/stack layout expected by the inline assembly backends.
- Uses `struct inflate_state` fields through copied locals: `wsize`, `wnext`, `window`, `hold`, `bits`, `lencode`, `distcode`, `lenbits`, `distbits`.
- Architecture-specific padding constants: `PAD_AVAIL_IN`, `PAD_AVAIL_OUT`.

## Control Flow
The function copies the relevant `z_stream` and `inflate_state` fields into a packed local struct, aligns the input pointer to reduce misaligned bit loads, and then selects one of two large inline assembly blocks depending on compilation target (`__amd64__` vs `__i386__`). The assembly performs the fast decode loop for literals and length/distance pairs, including second-level Huffman lookups, window-wrap handling, and optimized copy/set paths for common distances.

After the assembly loop breaks, the C wrapper reconstructs canonical zlib stream state from the mutated local registers: it trims consumed input bits back into `state->hold`/`state->bits`, updates `next_in`, `next_out`, `avail_in`, and `avail_out`, and preserves any status changes the assembly made.

## Dependencies
- Includes zlib internals `zutil.h`, `inftrees.h`, `inflate.h`, and `inffast.h`.
- Assumes exact knowledge of `inflate_state` layout and semantics.
- Requires compiler support for large inline assembly blocks and the targeted CPU instruction set.

## Integration Points
- Replaces the normal C `inflate_fast()` path when this contrib optimization is built in.
- Shares the same caller contract and stream-state side effects as zlib's standard inflate logic.
- Closely related to the separate standalone assembly source `inffast.S`.

## Risks
- The assembly contracts are highly fragile: field layout, calling convention, and bit-buffer invariants must all remain synchronized with zlib internals.
- The file is architecture-conditional and partially duplicates `inffast.S`, so fixes can diverge across implementations.
- Buffer safety depends on the `avail_in >= 6` / `avail_out >= 258` preconditions remaining true at call sites.

## Test/Build Signals
- Successful compilation on the intended target architecture is the first signal.
- Inflate regression tests must cover end-of-block, invalid code, and distance-too-far cases because the assembly writes those statuses directly.
- Performance benchmarking is the practical justification for keeping this file enabled.
