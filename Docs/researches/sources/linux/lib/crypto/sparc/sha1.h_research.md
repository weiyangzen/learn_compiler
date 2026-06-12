# Research: sources/linux/lib/crypto/sparc/sha1.h

## Purpose
This header connects SPARC64 SHA-1 crypto opcodes to the generic SHA-1 library.

## Important APIs/Data Structures
It defines `have_sha1_opcodes`, declares `sha1_sparc64_transform(struct sha1_block_state *state, const u8 *data, size_t nblocks)`, implements `sha1_blocks()`, and defines `sha1_mod_init_arch()`.

## Control Flow
`sha1_blocks()` chooses the SPARC64 assembly transform when the static branch is enabled, otherwise it calls `sha1_blocks_generic()`.  Initialization checks `HWCAP_SPARC_CRYPTO`, reads `%asr26`, tests `CFR_SHA1`, enables the static branch, and logs that the optimized implementation is active.

## Dependencies
It depends on SPARC ELF hardware capability bits, opcode definitions, pstate access, static branches, and the assembly routine in `sha1_asm.S`.

## Integration Points
`sha1.c` includes this header when SHA-1 architecture hooks are enabled.  The generic file continues to own buffering, padding, HMAC, exports, and FIPS self-test behavior.

## Risks
Feature detection must be exact to avoid executing unavailable crypto opcodes.  The assembly transform must preserve the generic `struct sha1_block_state` layout and process exactly `nblocks` full blocks.

## Test/Build Signals
SHA-1 and HMAC-SHA1 KUnit vectors should pass with and without SPARC opcode support.  Boot logs showing the optimized implementation message are a useful runtime signal on supported hardware.
