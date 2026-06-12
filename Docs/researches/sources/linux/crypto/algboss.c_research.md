# Research: sources/linux/crypto/algboss.c

## Purpose
This file implements the crypto algorithm manager (`cryptomgr`). It listens for algorithm registration and request notifications, asynchronously instantiates template-based algorithms on demand, and schedules self-tests for newly registered algorithms.

## Important APIs / Data Structures
- `struct cryptomgr_param` packages parsed template name, algorithm attributes, requested type/mask, and the target larval.
- `struct crypto_test_param` packages the algorithm and driver names plus type bits for self-test execution.
- Worker entry points:
  - `cryptomgr_probe()`
  - `cryptomgr_test()`
- Scheduling helpers:
  - `cryptomgr_schedule_probe()`
  - `cryptomgr_schedule_test()`
- `cryptomgr_notify()` is the notifier callback registered with the crypto core.

## Control Flow
- On `CRYPTO_MSG_ALG_REQUEST`, `cryptomgr_notify()` calls `cryptomgr_schedule_probe()`. That function parses a template-style algorithm name like `cbc(aes)` into one template name plus one or more nested `CRYPTOA_ALG` attributes, builds a synthetic `CRYPTOA_TYPE` attribute from the larval, and starts a kthread running `cryptomgr_probe()`.
- `cryptomgr_probe()` looks up the named template, repeatedly calls its `create()` method until it succeeds or fails permanently, and then completes the waiting larval as dead with the result stored in `larval->adult`.
- On `CRYPTO_MSG_ALG_REGISTER`, `cryptomgr_notify()` may call `cryptomgr_schedule_test()` if self-tests are enabled. That starts a kthread running `alg_test()` and then reports the result back through `crypto_alg_tested()`.
- `CRYPTO_MSG_ALG_LOADED` is ignored because registration completion is already handled by the core registry.
- Module init and exit simply register and unregister the notifier.

## Dependencies
- Uses the notifier and template APIs from `algapi.c`.
- Depends on kthreads, completions, RTNL attribute layout, and the self-test manager (`alg_test()` from `testmgr`).
- Consumes algorithm names and larvals produced by the crypto registry.

## Integration Points
- Acts as the runtime bridge between algorithm lookup failures and template instantiation.
- Acts as the runtime bridge between successful registration and deferred self-test completion.
- Complements `algapi.c`, which owns the underlying larval and registration machinery.

## Risks
- Template-name parsing supports nested template expressions and has to reject malformed strings safely; this parsing is easy to get wrong.
- Probe and self-test execution are asynchronous kthreads, so ordering and module references must be maintained carefully.
- A failed or stuck template `create()` path can delay or fail algorithm lookup in ways that callers only see as lookup errors.

## Test / Build Signals
- Built into `cryptomgr.o` together with `testmgr.o` when `CONFIG_CRYPTO_MANAGER2` is enabled.
- Module metadata identifies it as the Crypto Algorithm Manager.
- Behavior changes materially when `CONFIG_CRYPTO_SELFTESTS` is enabled, making that symbol the clearest validation signal for this file.
