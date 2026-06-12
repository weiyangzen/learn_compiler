# Research: sources/linux/include/crypto/sm3.h

## Purpose
This header defines SM3 hash constants, state structures, and direct helper APIs.

## Important APIs and Data Structures
Constants define digest and block sizes plus initial vector words. `struct sm3_block_state` and `struct sm3_ctx` hold hash state, byte count, and buffered data. APIs include `sm3_init()`, `sm3_update()`, `sm3_final()`, and one-shot `sm3()`.

## Control Flow
Callers initialize the context, feed input through update, and finalize a 32-byte digest, or use the one-shot helper for contiguous data.

## Dependencies
The header depends on Linux integer types.

## Integration Points
SM3 is used by Chinese cryptographic protocol support, SM2/SM4-related stacks, and crypto self-test code needing direct hash helpers.

## Risks
Context state must be kept distinct from SHA-256 despite similar block/digest sizes. Endian and padding behavior must match the SM3 standard.

## Test and Build Signals
Signals include SM3 known-answer tests, incremental update equivalence, padding boundary tests, and builds of SM3 consumers.
