# Research: sources/linux/crypto/tcrypt.c

## Purpose
`tcrypt.c` is the in-kernel “quick & dirty” crypto benchmark and self-test module. It allocates crypto transforms, drives large suites of cipher/hash/AEAD speed tests and algorithm tests based on module parameters, and intentionally does all useful work from module initialization.

## Important APIs And Data Structures
- Module parameters controlling dispatch: `alg`, `type`, `mask`, `mode`, `sec`, `num_mb`, `klen`.
- Buffer-management helpers: `testmgr_alloc_buf()`, `testmgr_free_buf()`, `sg_init_aead()`, `test_hash_sg_init()`.
- AEAD benchmark paths: `test_aead_speed()`, `test_mb_aead_speed()`, plus jiffies/cycles worker functions and `do_mult_aead_op()`.
- Hash benchmark paths: `test_hash_speed()`, `test_ahash_speed()`, and `test_ahash_speed_common()`.
- Skcipher benchmark paths: `test_cipher_speed()`, `test_acipher_speed()`, `test_skcipher_speed()`, `test_mb_skcipher_speed()`.
- Algorithm-verification helpers: `tcrypt_test()` and `do_test()`.
- Temporary memory pool: `tvmem[TVMEMSIZE]`, allocated during module init and freed before return.

## Control Flow
The main entry point is `tcrypt_mod_init()`, registered with `late_initcall()`. It allocates a small pool of pages into `tvmem`, clamps `num_mb` to at least 1, and then calls `do_test(alg, type, mask, mode, num_mb)`. `do_test()` is the central dispatcher: if `alg` is set it can verify or benchmark just that algorithm, otherwise it selects from a very large `switch(mode)` table covering synchronous/asynchronous hashes, skciphers, AEADs, and many specific algorithm families, including SM3, SM4, and Streebog.

Most benchmark helpers share the same structure. They allocate the requested transform, size and initialize scatterlists and request objects, set keys/auth sizes, then measure repeated encrypt/decrypt/digest operations either over a wall-clock window (`sec` seconds via jiffies) or over a fixed number of cycle-counted iterations when `sec == 0`. The multi-buffer variants queue multiple concurrent requests and wait for all completions through `crypto_wait_req()`.

`tcrypt_test()` is the narrow correctness path: it calls `alg_test()` on a named algorithm and treats `-EINVAL`/`-ECANCELED` specially for non-FIPS algorithms in FIPS mode. After `do_test()` completes, `tcrypt_mod_init()` reports failures if any occurred. On success it intentionally returns `-EAGAIN` unless FIPS mode is enabled, ensuring the module is not kept resident after running its init-time work.

## Dependencies
- Public crypto frontends: `<crypto/aead.h>`, `<crypto/hash.h>`, `<crypto/skcipher.h>`.
- Kernel timing, memory, module parameter, scatterlist, and FIPS support infrastructure.
- `"internal.h"` for shared test/algapi internals and `"tcrypt.h"` for benchmark templates.
- The wider crypto test manager via `alg_test()`.

## Integration Points
- This file is a consumer of many crypto algorithms rather than a provider. It is one of the main in-tree signals that specific algorithm names, priorities, and request semantics still work.
- The mode table explicitly references algorithms from this work item, including `sm3`, `streebog256`, `streebog512`, `ecb(sm4)`, `cbc(sm4)`, `ctr(sm4)`, `xts(sm4)`, `gcm(sm4)`, and `rfc4309(ccm(sm4))`.
- Because it uses public crypto allocation APIs, it exercises the same registration names that external users would request.

## Risks
- The file is intentionally broad and imperative, with large switch statements and many allocation/unwind paths. Resource-leak and partial-failure bugs are plausible if edits are made carelessly.
- Benchmark results depend on context, scheduling, and whether `sec` selects jiffies or cycle-based measurement; they are not stable correctness indicators by themselves.
- The module returns `-EAGAIN` on success outside FIPS mode by design. That can confuse users who expect a normal successful load code path.
- Because many benchmarks use ad hoc buffers and canned keys, they are not substitutes for exhaustive correctness tests.

## Test/Build Signals
- Build signals: successful compilation depends on the configured crypto frontends and test infrastructure.
- Runtime signals include explicit error logs for transform allocation, request allocation, setkey/setauthsize failures, and “one or more tests failed!” from `tcrypt_mod_init()`.
- The `mode` parameter is the key test-selection signal; `sec == 0` switches to cycle-based measurement, while positive `sec` runs timed benchmarks.
