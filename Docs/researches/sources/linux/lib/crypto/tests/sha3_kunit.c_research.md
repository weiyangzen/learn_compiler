# Research: sources/linux/lib/crypto/tests/sha3_kunit.c

## Purpose
This file registers KUnit tests and benchmarks for SHA-3 and SHAKE. It instantiates the shared hash-test template for SHA3-256, then adds direct one-shot tests for SHA3-224/256/384/512, SHAKE128/256, NIST SHAKE examples, variable input/output length sweeps, multi-squeeze behavior, and guarded-buffer handling.

## Important APIs/Data Structures
Template macros map `HASH` to `sha3_256`, `HASH_CTX` to `sha3_ctx`, and the update/final functions to `sha3_update()` and `sha3_final()`. Static expected-output arrays wrap each digest with 8-byte pre/post guard regions so overwrites are caught by memory comparison. Helper functions `shake()` and `shake_init()` select SHAKE128 or SHAKE256 by integer algorithm id.

## Control Flow
Basic SHA3/SHAKE tests compute a one-shot digest into `out + 8`, then compare the whole guarded array. NIST SHAKE tests check empty input and a 1600-bit repeated-`0xa3` input. `test_shake_all_lens_up_to_4096()` iterates input lengths 0..4096, derives output length by modular arithmetic, feeds outputs into SHA3-256, and compares a consolidated hash. `test_shake_multiple_squeezes()` compares one-shot SHAKE output with randomly partitioned `shake_squeeze()` calls. `test_shake_with_guarded_bufs()` compares regular and end-of-buffer inputs/outputs for every length up to 512.

## Dependencies
The file depends on `<crypto/sha3.h>`, `sha3-testvecs.h`, and `hash-test-template.h`. It uses KUnit allocation/assertion APIs, shared random helpers such as `rand_bytes_seeded_from_len()`, `rand_length()`, `rand_offset()`, and the shared `test_buf` provided by the template harness.

## Integration Points
It registers the `sha3` KUnit suite. The suite integrates with the generic SHA3 library through both incremental APIs (`sha3_update()`, `sha3_final()`, `shake_squeeze()`) and one-shot APIs (`sha3_224()`, `sha3_256()`, `shake128()`, `shake256()`).

## Risks
The SHAKE multi-squeeze path is stateful and vulnerable to off-by-one errors around zero-length parts and final squeeze handling; this file stresses that with randomized partitioning. Guarded tests use `test_buf` offsets rather than page-unmapped allocations, so they catch logical overwrites in comparisons but not all possible CPU faults.

## Test/Build Signals
Build success verifies the SHA3 API surface matches the template macros and local tests. Runtime KUnit output gives direct signals for per-algorithm digest mismatch, NIST vector mismatch, SHAKE all-length consolidated mismatch, multi-squeeze inconsistency, or guarded-buffer mismatch.
