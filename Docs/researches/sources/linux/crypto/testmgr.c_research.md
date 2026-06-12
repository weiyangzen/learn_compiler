# Research: sources/linux/crypto/testmgr.c

## Purpose

`sources/linux/crypto/testmgr.c` is the Linux kernel crypto self-test harness for registered algorithms. It maps algorithm names to test suites, allocates the corresponding crypto transform/request objects, executes known-answer and negative-path vectors, and optionally runs slower randomized differential tests against generic implementations. The exported entry point is `alg_test()`, which the crypto subsystem can call when algorithms are registered or loaded. When `CONFIG_CRYPTO_SELFTESTS` is disabled, the same symbol degrades to a no-op returning success.

## Important APIs and Data Structures

### Top-level descriptors

- `struct alg_test_desc` binds an algorithm name to:
  - `generic_driver`, used for differential testing against a generic implementation.
  - `test`, a family-specific executor such as `alg_test_hash()`, `alg_test_aead()`, or `alg_test_skcipher()`.
  - `fips_allowed`, which gates execution in FIPS mode.
  - `suite`, a tagged union of vector suites for AEAD, cipher, compression, hash, DRBG, asymmetric cipher, signature, and KPP algorithms.
- `alg_test_descs[]` is the central registry of testable algorithms and must stay sorted because lookup uses binary search in `alg_find_test()`.

### Test configuration and scatter/gather layout

- `struct test_sg_division` describes one scatterlist chunk: proportional length, offset, optional alignmask-relative offset, hash flush behavior, and whether to disable SIMD for that segment.
- `struct testvec_config` describes how a single logical vector is exercised:
  - in-place vs out-of-place mode,
  - request flags,
  - source/destination scatterlist partitioning,
  - IV and key misalignment,
  - hash finalization mode (`final`, `finup`, `digest`),
  - SIMD-disable toggles.
- `default_cipher_testvec_configs[]` and `default_hash_testvec_configs[]` define the standard fast-test coverage matrix, including aligned, misaligned, split, page-crossing, and may-sleep cases.
- `struct test_sglist` and `struct cipher_test_sglists` hold allocated backing buffers plus constructed scatterlists for hash, skcipher, and AEAD tests.

### Buffer safety helpers

- `__testmgr_alloc_buf()`, `testmgr_alloc_buf()`, `init_test_sglist()`, and peers allocate page-backed buffers for controlled alignment and overrun detection.
- `testmgr_poison()` and `testmgr_is_poison()` fill/check guard regions with `0xfe`.
- `verify_correct_output()` validates produced bytes and optionally confirms poison bytes after each chunk remain intact.
- `is_test_sglist_corrupted()` detects illegal mutation of scatterlist metadata by implementations under test.

### Family-specific execution paths

- Hash:
  - `test_shash_vec_cfg()` and `test_ahash_vec_cfg()` exercise both shash and ahash APIs when available.
  - `test_hash_vs_generic_impl()` generates random vectors using a generic implementation and replays them through the implementation under test.
- AEAD:
  - `test_aead_vec_cfg()` validates setkey/setauthsize behavior, request integrity, output bytes, and expected authentication failures.
  - `test_aead_slow()` adds generic-implementation differential testing plus randomized inauthentic-input checks.
- Symmetric cipher:
  - `test_cipher()` covers legacy `crypto_cipher` one-block APIs.
  - `test_skcipher_vec_cfg()` covers request-based skcipher implementations, request integrity, output validation, and IV output checks.
  - `test_skcipher_vs_generic_impl()` performs randomized differential testing.
- Other families:
  - `test_acomp()` covers compression/decompression round trips and known-output decompression vectors.
  - `drbg_cavs_test()` replays DRBG CAVS vectors through `crypto_rng`.
  - `do_test_kpp()`, `test_akcipher_one()`, and `test_sig_one()` cover KPP, asymmetric cipher, and signature primitives, including generated/public-key-only cases where applicable.

### Kernel/crypto APIs used directly

- Allocation and teardown:
  - `crypto_alloc_*()`, `crypto_free_*()`
  - request allocators like `ahash_request_alloc()`, `skcipher_request_alloc()`, `aead_request_alloc()`, `acomp_request_alloc()`, `kpp_request_alloc()`, `akcipher_request_alloc()`
- Request execution:
  - `crypto_wait_req()`, `crypto_req_done()`, `DECLARE_CRYPTO_WAIT()`
  - `crypto_ahash_*`, `crypto_shash_*`, `crypto_skcipher_*`, `crypto_aead_*`, `crypto_acomp_*`, `crypto_kpp_*`, `crypto_akcipher_*`, `crypto_sig_*`, `crypto_drbg_*`
- Memory and SG machinery:
  - `sg_init_table()`, `sg_set_buf()`, `sg_mark_end()`, `sg_init_one()`
  - `iov_iter_kvec()`, `copy_from_iter()`
- Execution controls:
  - `cond_resched()`
  - `crypto_disable_simd_for_test()` / `crypto_reenable_simd_for_test()`
  - `DO_ONCE(testmgr_onetime_init)`

## Control Flow

1. `alg_test()` is the exported dispatcher.
2. It short-circuits when self-tests are globally disabled outside FIPS mode via module param `notests`.
3. One-time initialization validates internal metadata:
   - `alg_check_test_descs_order()` warns if `alg_test_descs[]` is unsorted or duplicated.
   - `alg_check_testvec_configs()` warns if default scatter/config layouts are invalid.
4. The dispatcher resolves the algorithm in `alg_test_descs[]` with `alg_find_test()`:
   - legacy `CRYPTO_ALG_TYPE_CIPHER` and `CRYPTO_ALG_TYPE_LSKCIPHER` names are normalized through `ecb(<alg>)`.
   - both the logical algorithm name and driver name may be tested if both have descriptors.
5. In FIPS mode, disallowed algorithms are rejected through `alg_fips_disabled()`. If a self-test later fails, `alg_test()` calls `fips_fail_notify()` and panics.
6. Family-specific handlers allocate the correct transform and request objects, iterate through static vectors, and then optionally run slower randomized tests when `CONFIG_CRYPTO_SELFTESTS_FULL` is enabled and `noslowtests` is false.

### Representative per-vector flow

- Hash:
  - Build a scatterlist from `testvec_config`.
  - Set key when present and validate expected keying errors.
  - Execute one of `digest`, `init/update/final`, or `init/update/finup`.
  - For reimport configurations, export/import intermediate state and verify state-buffer guards.
  - Compare digest bytes and poison guards.
- AEAD/skcipher:
  - Apply key and IV/authsize setup.
  - Build src/dst scatterlists with in-place or out-of-place layouts.
  - Poison request context.
  - Submit encrypt/decrypt request and wait synchronously.
  - Verify the implementation did not mutate request bookkeeping or scatterlist descriptors.
  - Validate expected status code and output bytes, plus output IV for skcipher when supplied.
- Slow differential tests:
  - Synthesize random vectors using the generic implementation.
  - Randomize memory layout/configuration with `generate_random_testvec_config()`.
  - Replay through the implementation under test.
  - For AEAD, also synthesize or mutate inauthentic ciphertext/AAD pairs and require decryption failure.

## Dependencies

### Header and subsystem dependencies

- Public crypto interfaces:
  - `<crypto/aead.h>`, `<crypto/hash.h>`, `<crypto/skcipher.h>`, `<crypto/rng.h>`, `<crypto/drbg.h>`, `<crypto/akcipher.h>`, `<crypto/kpp.h>`, `<crypto/acompress.h>`, `<crypto/sig.h>`
- Internal crypto interfaces:
  - `<crypto/internal/cipher.h>`
  - `<crypto/internal/simd.h>`
  - `"internal.h"`
  - `"testmgr.h"` when self-tests are enabled
- Core kernel facilities:
  - module parameters, FIPS state, scatterlists, slab/page allocators, strings, iterators, random helpers, and `DO_ONCE`.

### Source-local dependency shape

- The file relies on `testmgr.h` for the large body of static vector definitions and vector structure types.
- `internal.h` and internal crypto headers provide helpers/macros not intended for ordinary external callers, which matches the file’s role as a core self-test component rather than a generic library.

## Integration Points

- `alg_test()` is exported with `EXPORT_SYMBOL_GPL`, making this file the external interface used by the crypto subsystem for algorithm self-validation.
- Module parameters integrate it with kernel boot/runtime configuration:
  - `notests`
  - `noslowtests` under `CONFIG_CRYPTO_SELFTESTS_FULL`
  - `fuzz_iterations` under `CONFIG_CRYPTO_SELFTESTS_FULL`
- FIPS integration is explicit:
  - skipped vectors via per-vector `fips_skip`
  - per-algorithm `fips_allowed`
  - `CRYPTO_ALG_FIPS_INTERNAL` handling when no test exists
  - panic-on-failure semantics in FIPS mode
- SIMD toggling integrates with implementations that have SIMD and non-SIMD paths, allowing the harness to probe both execution modes and alignment-sensitive behavior.

## Risks

- `alg_test_descs[]` correctness is critical. Binary search assumes sort order; the file only warns on bad ordering during one-time init, so misordered descriptors can silently route tests incorrectly after the warning.
- Differential testing depends on generic implementation availability and correctness. If `crypto_alloc_*()` for the generic driver returns `-ENOENT`, comparison coverage is skipped with a warning rather than failing.
- Slow randomized coverage is configuration-sensitive:
  - disabled entirely unless `CONFIG_CRYPTO_SELFTESTS_FULL` is set,
  - suppressed at runtime by `noslowtests`,
  - shaped by `fuzz_iterations`.
- Some negative-path behavior is intentionally permissive, especially AEAD where `einval_allowed` acknowledges that malformed inauthentic inputs may fail earlier with `-EINVAL` rather than `-EBADMSG`.
- Memory-layout stress is strong but finite. `testvec_config` permutations focus on alignment, split, and page-boundary edge cases, yet they cannot exhaust all scatterlist aliasing and async scheduling combinations.
- In FIPS mode, any unexpected self-test failure becomes fatal via `panic()`, so changes to this file or its vector data have system-availability impact.

## Test/Build Signals

- Build-time configuration signals:
  - `CONFIG_CRYPTO_SELFTESTS` controls whether `alg_test()` is real or a no-op.
  - `CONFIG_CRYPTO_SELFTESTS_FULL` enables slow/randomized testing controls.
- Runtime logging is the primary observable signal:
  - `pr_err()`/`pr_warn()`/`pr_info()` identify the family, driver, vector/config name, and failure mode.
  - missing test coverage is logged as `alg: No test for <alg> (<driver>)`.
  - in FIPS mode, successful tests are explicitly logged and failures trigger `fips_fail_notify()` plus panic.
- Internal validation signals:
  - `WARN_ON()` guards detect invalid test configurations, descriptor ordering issues, impossible lengths, and various contract violations.
  - poison-byte checks and request/SG metadata checks act as runtime assertions against memory corruption and API misuse by algorithm implementations.
- Scheduling/build assumptions:
  - many test paths call `cond_resched()`, indicating these loops are expected to run in contexts where long-running self-tests must remain scheduler-friendly.
  - `MODULE_IMPORT_NS("CRYPTO_INTERNAL")` shows this file consumes internal crypto namespace exports, reinforcing that it is tightly coupled to kernel crypto internals rather than a standalone test utility.
