# Research: sources/linux/crypto/api.c

## Purpose
Provides core algorithm lookup, lazy instantiation, transform allocation, lifetime handling, and completion helpers for the Linux crypto subsystem. This is central infrastructure rather than a specific algorithm implementation.

## Important APIs/data structures
- Global registry state: `crypto_alg_list`, `crypto_alg_sem`, `crypto_chain`.
- `crypto_mod_get()` / `crypto_mod_put()`: pair module references with algorithm references.
- Larval helpers: `crypto_larval_alloc()`, `crypto_larval_wait()`, `crypto_larval_kill()`, `crypto_schedule_test()`.
- Lookup/allocation path: `crypto_alg_mod_lookup()`, `crypto_alloc_base()`, `crypto_alloc_tfm_node()`, `crypto_find_alg()`.
- Transform lifecycle: `__crypto_alloc_tfmgfp()`, `crypto_create_tfm_node()`, `crypto_clone_tfm()`, `crypto_destroy_tfm()`.
- Utility exports: `crypto_has_alg()`, `crypto_req_done()`, `crypto_destroy_alg()`, `crypto_request_clone()`.

## Control flow
- Lookup begins in `crypto_alg_mod_lookup()`, which enforces internal-flag matching and calls `crypto_larval_lookup()`.
- `crypto_larval_lookup()` first checks loaded algorithms, optionally requests modules, then creates or waits on larval placeholders when probing or testing is still in progress.
- `crypto_larval_wait()` blocks on completion, triggers boot-time tests when needed, and retries if resolution returns another larval or a transient condition such as `-EAGAIN`.
- Allocation paths (`crypto_alloc_base()` and `crypto_alloc_tfm_node()`) loop on `-EAGAIN`, obtain an algorithm, allocate transform memory, run frontend init plus `cra_init`, and return a typed transform region.
- Destruction reverses the process: optional `cra_exit`, type-specific exit, algorithm/module reference drop, and sensitive memory free.

## Dependencies
- Internal crypto registry helpers from `"internal.h"`.
- Linux notifier, module loader, completion, refcount, and slab infrastructure.
- Optional boot-time selftest gating via `CONFIG_CRYPTO_SELFTESTS`.

## Integration points
- This file is the main bridge between crypto algorithm providers and consumers across the kernel.
- Algorithm managers/probers attach through `crypto_chain` notifications and `CRYPTO_MSG_*` events.
- Frontend types such as cipher, shash, skcipher, and others build on these allocation and destruction primitives.

## Risks
- Concurrency is non-trivial: registry access mixes list traversal, module refcounts, completions, and notifier callbacks.
- Larval/test handling has multiple retry/error paths; subtle state mistakes could surface as hangs, timeouts, or incorrect `-EAGAIN` behavior.
- FIPS/internal/tested flag filtering is security-sensitive; incorrect masking could expose disallowed algorithms.

## Test/build signals
- Build signal: compiled as the crypto core API and exports many GPL symbols.
- Runtime signal: module autoload is attempted through `request_module("crypto-%s", ...)` and `request_module("cryptomgr")`.
- Selftest signal: boot-test completion uses the static key `__crypto_boot_test_finished` when built with selftests.
