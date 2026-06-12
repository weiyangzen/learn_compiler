# Research: sources/linux/include/crypto/streebog.h

## Purpose
This header defines constants and state structures for the Streebog/GOST R 34.11-2012 hash algorithm.

## Important APIs and Data Structures
Constants define 256-bit and 512-bit digest sizes and the 64-byte block size. `struct streebog_uint512` represents 512-bit counters/accumulators, and `struct streebog_state` stores hash state, byte count, checksum, and block buffer.

## Control Flow
Implementation code uses the state to absorb 64-byte blocks, update length/checksum accumulators, and finalize either a 256-bit or 512-bit digest.

## Dependencies
The header depends on Linux integer types.

## Integration Points
Streebog crypto providers and self-tests include this header to share state layout and digest-size constants.

## Risks
The 512-bit counter/checksum arithmetic and finalization rules are standards-sensitive. Digest-size variants share state but require different initialization/truncation behavior.

## Test and Build Signals
Signals include Streebog-256 and Streebog-512 known-answer tests, padding boundary tests, counter overflow coverage, and provider builds.
