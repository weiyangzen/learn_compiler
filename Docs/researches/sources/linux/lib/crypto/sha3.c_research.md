# Research: sources/linux/lib/crypto/sha3.c

## Purpose
This file implements SHA-3 fixed-output hashes and SHAKE extendable-output functions using the Keccak-f[1600] sponge construction, with optional architecture hooks.

## Important APIs/Data Structures
Exports include `__sha3_update()`, `sha3_final()`, `shake_squeeze()`, one-shot `sha3_224()`, `sha3_256()`, `sha3_384()`, `sha3_512()`, `shake128()`, and `shake256()`. Key state types are `struct __sha3_ctx`, `struct sha3_ctx`, `struct shake_ctx`, and `struct sha3_state`.

## Control Flow
The generic permutation converts state words between little-endian storage and native-endian operations, runs 24 Keccak rounds, then stores little-endian state. Update XORs data into the sponge at `absorb_offset`, permuting after each full rate block. SHA-3 finalization applies `0x06` domain separation and multi-rate padding. SHAKE squeezing applies `0x1f`, marks absorbing complete, then repeatedly permutes and copies rate bytes.

## Dependencies
It uses crypto XOR helpers, SHA-3 definitions, unaligned access helpers, exports, module hooks, and `fips.h`. Architecture hooks may define `sha3_keccakf`, `sha3_absorb_blocks`, and one-shot arch functions via `$(SRCARCH)/sha3.h`.

## Integration Points
Generic init helpers are expected from SHA-3 headers. Architecture hooks can accelerate either block absorption/permutation or whole one-shot hashes while keeping public APIs unchanged.

## Risks
Absorb and squeeze phases share offsets; updating after squeezing triggers a warning and indicates misuse. Domain separation constants distinguish SHA-3 from SHAKE and must remain exact. Endianness conversion is central to cross-architecture correctness.

## Test/Build Signals
SHA-3/SHAKE KUnit vectors, FIPS SHA3-256 self-test, and architecture fallback/fast-path comparison are the major validation signals.
