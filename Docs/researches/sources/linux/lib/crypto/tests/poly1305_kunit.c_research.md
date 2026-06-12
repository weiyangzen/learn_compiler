# Research: sources/linux/lib/crypto/tests/poly1305_kunit.c

## Purpose

`poly1305_kunit.c` instantiates the shared hash test template for Poly1305 and adds Poly1305-specific arithmetic edge-case tests. It validates normal MAC operation under a deterministic key, context/update/final behavior, all-ones accumulator stress, modular reduction boundaries, and optional throughput.

## Important APIs/Data Structures

- `test_key[POLY1305_KEY_SIZE]` is the deterministic key used to adapt Poly1305 to the unkeyed hash template.
- `poly1305()` is a local one-shot wrapper around `poly1305_init()`, `poly1305_update()`, and `poly1305_final()`.
- `poly1305_init_withtestkey()` and `poly1305_withtestkey()` bind the template to `test_key`.
- Template macros map to `struct poly1305_desc_ctx`, `POLY1305_DIGEST_SIZE`, and the Poly1305 init/update/final APIs.
- `test_poly1305_allones_keys_and_message()` and `test_poly1305_reduction_edge_cases()` provide algorithm-specific stress.

## Control Flow

Suite initialization fills `test_key` deterministically and allocates the shared guarded buffer. The template-generated cases then run known-answer, length-sweep, incremental, guard-page, overlap, alignment, zeroization, interrupt-context, and benchmark tests. The all-ones test initializes two contexts with an all-ones key, repeatedly updates a cumulative MAC context with all-ones data of lengths 0..4096, feeds each temporary MAC into a second context, and compares the final MAC. The reduction-edge test uses `r_key=1` and `s_key=0` to craft near-modulus polynomial values and checks expected reduced MAC bytes.

## Dependencies

The file depends on `<crypto/poly1305.h>`, `poly1305-testvecs.h`, and `hash-test-template.h`. Through the template it depends on KUnit, guarded vmalloc buffers, IRQ-context KUnit helpers, atomics, and timekeeping.

## Integration Points

The suite registers as `poly1305`. It bridges the Poly1305 MAC API into the shared hash-template interface and uses Poly1305-specific vectors for arithmetic paths that generic hash tests cannot target directly.

## Risks

Poly1305 correctness depends on key clamping, accumulator carry handling, and reduction modulo `2**130 - 5`; the custom tests deliberately target those areas. The local one-shot wrapper exists only in the test file, so it should not be mistaken for an exported API. The template assumes finalization zeroizes contexts and that output/source overlap is supported.

## Test/Build Signals

Build success requires the Poly1305 crypto API and matching vector symbols. Runtime success means all shared template tests pass, the all-ones MAC-of-MACs equals `poly1305_allones_macofmacs`, reduction boundary cases match their expected MACs, and the benchmark skips unless enabled.
