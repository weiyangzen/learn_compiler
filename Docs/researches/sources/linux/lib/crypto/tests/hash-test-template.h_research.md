# Research: sources/linux/lib/crypto/tests/hash-test-template.h

## Purpose

`hash-test-template.h` is a macro-driven KUnit test template for kernel hash-like primitives. Includers define hash API macros and provide matching vectors, and the template generates common correctness, safety, interrupt-context, HMAC, and benchmark cases.

## Important APIs/Data Structures

- Required hash macros include `HASH`, `HASH_CTX`, `HASH_SIZE`, `HASH_INIT`, `HASH_UPDATE`, and `HASH_FINAL`.
- Optional HMAC macros include `HMAC_KEY`, `HMAC_CTX`, `HMAC_PREPAREKEY`, `HMAC_INIT`, `HMAC_UPDATE`, `HMAC_FINAL`, `HMAC`, and `HMAC_USINGRAWKEY`.
- `TEST_BUF_LEN` is 16384 bytes; `test_buf` points to a guarded buffer whose end is followed by an unmapped guard page.
- `hash_suite_init()` and `hash_suite_exit()` allocate and release the guarded buffer.
- `HASH_KUNIT_CASES` expands to the generated generic test cases and, when HMAC macros are present, the HMAC test.
- `benchmark_hash()` provides a benchmark case that includers normally place last.

## Control Flow

The suite initializer allocates a page-aligned `vmalloc()` region and points `test_buf` at its final 16 KiB, making overreads past the end fault through the guard page. The vector test regenerates deterministic data from each vector length and compares `HASH()` output. The length sweep hashes outputs for all lengths 0..4096 into a final consolidated digest. Other tests compare one-shot and incremental paths, place input/output/context buffers against the guard page, test output/input aliasing, vary data and digest alignment, verify finalization zeroizes the context, and exercise task/softirq/hardirq concurrent usage. If HMAC support is configured, the HMAC case consolidates HMAC outputs across many message and key lengths and verifies final-context zeroization. The benchmark warms up and then measures fixed lengths with preemption disabled.

## Dependencies

The template depends on `<kunit/run-in-irq-context.h>`, `<kunit/test.h>`, `<linux/vmalloc.h>`, timekeeping helpers, atomics, memory helpers, and the includer's hash API. It also depends on includer-provided `hash_testvecs`, `hash_testvec_consolidated`, and optionally `hmac_testvec_consolidated`.

## Integration Points

It is included by concrete KUnit drivers such as MD5, SHA-1, SHA-224, GHASH, POLYVAL, and Poly1305 tests. It intentionally emits `static` functions and macros inside the including translation unit, so each includer specializes the same test logic for its own API.

## Risks

The deterministic random generator must remain synchronized with generated vector headers. The template assumes `HASH_FINAL()` zeroizes its context; algorithms that cannot or should not expose that behavior would need a separate path. Guard-page tests intentionally depend on allocation layout and may expose architecture assembly overread bugs. Interrupt-context tests stress APIs that may use vector/FPU state or shared scratch state incorrectly.

## Test/Build Signals

Build success confirms the includer supplied all required macros and vector symbols with matching sizes. Runtime signals include vector matches, consolidated 0..4096 digest matches, one-shot/incremental consistency, no guard-page faults, correct aliasing behavior, alignment-invariant output, zeroized contexts, IRQ-context correctness, optional HMAC correctness, and benchmark output only under `CONFIG_CRYPTO_LIB_BENCHMARK`.
