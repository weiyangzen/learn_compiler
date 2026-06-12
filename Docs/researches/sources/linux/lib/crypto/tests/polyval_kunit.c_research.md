# Research: sources/linux/lib/crypto/tests/polyval_kunit.c

## Purpose

`polyval_kunit.c` adapts POLYVAL to the shared hash KUnit template and adds POLYVAL-specific tests. It verifies generated vectors, RFC 8452 compatibility, all-ones carryless-multiplication stress, guarded and minimally aligned key preparation, interrupt-context key preparation, and optional benchmarking.

## Important APIs/Data Structures

- `static struct polyval_key test_key` is the fixed prepared key used by template tests.
- `polyval_init_withtestkey()` and `polyval_withtestkey()` wrap `polyval_init()` and `polyval()` with that key.
- Template macros bind `HASH`, `HASH_CTX`, `HASH_SIZE`, `HASH_INIT`, `HASH_UPDATE`, and `HASH_FINAL` to POLYVAL.
- `test_polyval_rfc8452_testvec()` embeds a direct AES-GCM-SIV RFC example.
- `check_key_consistency()` compares prepared keys and their resulting hashes.
- `struct polyval_irq_test_state` carries expected key-preparation results for IRQ-context testing.

## Control Flow

Suite initialization deterministically generates and prepares a raw POLYVAL key, then allocates the shared guarded buffer. Template-generated cases perform common hash correctness and safety checks. The RFC test prepares a specified key, hashes the specified data, and compares to the RFC expected hash. The all-ones test hashes all-ones data for lengths 0..4096 in 16-byte increments and consolidates the results. Guarded-key and minimal-alignment tests compare prepared keys and outputs across normal, guard-page-adjacent, and minimally aligned storage. The IRQ test runs `polyval_preparekey()` through `kunit_run_irq_test()`.

## Dependencies

The file depends on `<crypto/gf128hash.h>`, `polyval-testvecs.h`, and `hash-test-template.h`. Through the template and custom tests it also uses KUnit, vmalloc guard buffers, memory helpers, alignment checks, interrupt-context helpers, and benchmarking gates.

## Integration Points

The suite registers as `polyval`. It integrates POLYVAL APIs from the GF(2^128) hash library with the generic hash test template and checks compatibility with the RFC 8452 POLYVAL usage.

## Risks

POLYVAL implementations may have architecture-specific carryless multiplication and vector/FPU assumptions, so all-ones, alignment, and IRQ tests are important. The fixed-key template adaptation is not arbitrary-key coverage by itself. The minimal alignment test asserts that `struct polyval_key` alignment is sufficient even if optimized assembly prefers stronger alignment.

## Test/Build Signals

Build success requires POLYVAL symbols and vector data. Runtime success means template tests pass, the RFC 8452 example matches, all-ones consolidation matches, guarded/minimally aligned prepared keys are consistent, IRQ key preparation matches task-context preparation, and benchmarking skips unless enabled.
