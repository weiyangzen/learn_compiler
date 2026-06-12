# Research: sources/gcc/zlib/contrib/masmx64/inffas8664.c

## Purpose
- This C file is the AMD64 glue layer that adapts zlib's `inflate_fast()` state to the external MASM routine `inffas8664fnc`.
- It preserves the public zlib `inflate_fast()` entry point while moving the performance-critical decode loop into assembly.

## Important APIs/Data Structures
- The key data structure is `struct inffast_ar`, a packed bridge object that snapshots the zlib stream pointers, Huffman tables, bit accumulator, output window metadata, and a `status` result code expected by the assembly routine.
- The only exported routine in this file is `inflate_fast(z_streamp strm, unsigned start)` when `ASMINF` is enabled.
- The compile-time constants `PAD_AVAIL_IN` and `PAD_AVAIL_OUT` encode the minimum input and output slack required by the assembler decoder loop.

## Control Flow
- The function copies the relevant `inflate_state` fields into a local `inffast_ar`, derives `last` and `end` bounds by subtracting the pad constants, and aligns the input pointer so the assembly can load from a favorable boundary.
- It calls `inffas8664fnc(&ar)` to perform the literal/length/distance decode loop entirely in assembly.
- After the call it translates `ar.status` into zlib error modes and messages, backs out any over-read bytes from the bit buffer, and writes the updated input/output/hold/bits state back into `strm` and `inflate_state`.

## Dependencies
- This wrapper depends on `zutil.h`, `inftrees.h`, `inflate.h`, and `inffast.h` for zlib types and the surrounding inflate state machine.
- It also depends on the assembly routine obeying the exact `inffast_ar` layout; the field comments document both 32-bit and 64-bit offsets for that reason.

## Integration Points
- Builds enable this path by compiling `inffas8664.c`, assembling `inffasx64.asm`, and defining `ASMINF` so zlib dispatches to this version of `inflate_fast()`.
- The wrapper integrates with the standard inflate state machine by only entering when the usual `inflate_fast()` preconditions hold: `state->mode == LEN`, enough input/output slack exists, and `state->bits < 8`.

## Risks
- The bridge struct must stay perfectly synchronized with the assembler's expectations; changing a field type or ordering in the wrapper would break decoding immediately.
- Its correctness relies on subtle invariants around `avail_in`, `avail_out`, and bit-buffer rollback, so bugs can appear as rare decompression corruption instead of obvious control-flow failure.

## Test/Build Signals
- The file carries Mark Adler's original `inflate_fast()` contract comments, including the six-byte and 258-byte slack assumptions, which are the core behavioral signals for maintainers.
- A successful build requires `ASMINF` and an object file from `inffasx64.asm`; runtime validation is whatever zlib's inflate regression tests and decompression consumers exercise.
