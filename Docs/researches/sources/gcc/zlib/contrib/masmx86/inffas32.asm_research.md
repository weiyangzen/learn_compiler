# Research: sources/gcc/zlib/contrib/masmx86/inffas32.asm

## Purpose
- This file is the 32-bit MASM implementation of `inflate_fast()`, derived from `inffast.S` and tuned for Windows x86 builds.
- It exists to accelerate zlib's decompression hot path on x86, with both a scalar path and an MMX-assisted path selected at runtime.

## Important APIs/Data Structures
- The exported symbol is `_inflate_fast`, and the file also exposes the mutable global `inflate_fast_use_mmx` used to cache the CPU capability decision.
- It encodes `inflate_state` field offsets such as `lencode_state`, `distcode_state`, `lenbits_state`, `distbits_state`, `wsize_state`, `write_state`, `window_state`, `hold_state`, and `bits_state`.
- Three embedded error-message labels correspond to the zlib BAD/TYPE transitions: invalid literal/length code, invalid distance code, and invalid distance too far back.

## Control Flow
- The prologue snapshots registers, derives the aligned input/output bounds from `avail_in`, `avail_out`, and the wrapper arguments, then loads the Huffman tables and bit masks.
- A CPUID/MMX probe runs once and stores the result in `inflate_fast_use_mmx`, after which execution takes either the scalar decode loop or the MMX decode loop.
- Both loops decode literals and length/distance pairs, copy back-references from the output buffer or window, update the stream state on exit, and set `inflate_state->mode` and `strm->msg` on error or end-of-block.

## Dependencies
- The assembly depends on MASM for 32-bit COFF output, the 32-bit zlib `inflate_state` layout, and optional MMX support on the target CPU.
- It is tightly coupled to zlib's table encoding and to compile-time switches like `NO_GUNZIP` and the `zlib122sup` structure-offset adjustment noted in comments.

## Integration Points
- This file is meant to be linked into zlib builds that define `ASMINF`, as described by the neighboring readme and Windows makefile examples.
- It integrates directly with the normal inflate state machine by mutating `next_in`, `avail_in`, `next_out`, `avail_out`, `hold`, `bits`, `mode`, and `msg` in place.

## Risks
- The runtime MMX path adds another correctness surface, especially because it maintains a parallel implementation of the scalar decode loop.
- Like the 64-bit assembly, the file is structurally fragile: a state-layout or decode-table format change can silently invalidate the optimization.

## Test/Build Signals
- The comments include concrete MASM commands such as `ml /coff /Zi /c /Flinffas32.lst inffas32.asm` and a `NO_GUNZIP` variant, which are the primary build signals.
- The header claims successful historical testing across several compilers and notes relative speed to `inffast.S`, which serves as the main validation note in the file itself.
