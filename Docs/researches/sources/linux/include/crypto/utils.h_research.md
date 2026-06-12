# Research: sources/linux/include/crypto/utils.h

## Purpose
This header provides small crypto utility helpers for XOR operations and constant-time memory inequality checks.

## Important APIs and Data Structures
`__crypto_xor()` is the out-of-line XOR primitive. `crypto_xor()` XORs a source into a destination, `crypto_xor_cpy()` XORs two sources into a destination with word-sized optimizations, and `crypto_memneq()` returns whether two buffers differ without data-dependent early exit.

## Control Flow
Callers use XOR helpers in block modes, MACs, and tweak updates. `crypto_memneq()` scans all bytes through a constant-time accumulator and returns nonzero only if any byte differs.

## Dependencies
The header depends on unaligned access helpers, compiler attributes, and Linux integer types.

## Integration Points
Many symmetric crypto modes and authentication checks include this header for common operations that need consistent optimization and timing behavior.

## Risks
`crypto_memneq()` must not be replaced by normal `memcmp()` for secret comparisons. XOR helpers assume valid non-overlapping or supported-overlap buffers according to their implementation contract and size argument.

## Test and Build Signals
Signals include XOR correctness tests for aligned and unaligned buffers, constant-time comparison behavior in review/static analysis, and mode self-tests that rely on XOR chaining.
