# Research: sources/linux/lib/crypto/sparc/sha256_asm.S

## Purpose
This file implements the SPARC64 SHA-256 block transform using hardware SHA opcodes.

## Important APIs/Data Structures
It exposes `sha256_sparc64_transform`, with `%o0` holding the state pointer, `%o1` the input pointer, and `%o2` the number of 64-byte blocks.  Eight state words are held in floating-point registers.

## Control Flow
The routine enters VIS half context, loads the current chaining state, checks input alignment, and loops over all blocks.  The aligned path loads eight doublewords directly; the unaligned path uses `alignaddr` and `faligndata` to synthesize aligned input registers.  Each iteration invokes the `SHA256` opcode macro, decrements the block count, and advances by 64 bytes before storing the final state.

## Dependencies
It depends on Linux linkage macros, SPARC opcode macros, and VIS context helpers.  CPU feature checks are supplied by `sparc/sha256.h`.

## Integration Points
The generic SHA-224/SHA-256 update and final paths call this through `sha256_blocks()` when enabled.  It updates `struct sha256_block_state` in place.

## Risks
Unaligned input handling, state store offsets, and block loop decrementing are sensitive.  The routine assumes full blocks and a nonzero block count from the generic caller.

## Test/Build Signals
SPARC64 build coverage confirms assembly and linkage.  SHA-224/SHA-256 KUnit vectors with aligned and unaligned input buffers are the main runtime signal.
