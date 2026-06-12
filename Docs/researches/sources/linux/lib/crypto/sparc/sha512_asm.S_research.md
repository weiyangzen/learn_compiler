# Research: sources/linux/lib/crypto/sparc/sha512_asm.S

## Purpose
This file implements the SPARC64 SHA-512 block transform using hardware SHA opcodes.

## Important APIs/Data Structures
It exposes `sha512_sparc64_transform`, taking `%o0` as the digest/state pointer, `%o1` as data, and `%o2` as the number of 128-byte blocks.  The eight 64-bit state words and message words are stored in paired floating-point registers.

## Control Flow
The routine enters full VIS context, loads state doublewords, checks input alignment, and loops over 128-byte blocks.  The aligned path loads sixteen doublewords directly.  The unaligned path aligns the base pointer and uses `faligndata` to assemble the same sixteen message words.  Each iteration invokes `SHA512`, decrements the block count, and advances by 128 bytes before storing the final state.

## Dependencies
It depends on Linux linkage macros, SPARC opcode macros, and VIS assembly helpers.  `sparc/sha512.h` performs feature detection before calling it.

## Integration Points
The generic SHA-384/SHA-512 code reaches this routine through `sha512_blocks()`.  It updates `struct sha512_block_state` in place and leaves buffering/padding to C code.

## Risks
The wider block size makes alignment assembly and state offsets more error-prone.  VIS state management must be balanced.  The routine assumes callers provide only full blocks and a valid block count.

## Test/Build Signals
SPARC64 build coverage checks syntax and linkage.  SHA-384/SHA-512 KUnit vectors, including unaligned input cases, validate runtime behavior.
