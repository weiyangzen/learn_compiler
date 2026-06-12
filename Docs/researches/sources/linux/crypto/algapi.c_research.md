# Research: sources/linux/crypto/algapi.c

## Purpose
This file is the central low-level registry and lifecycle manager for crypto algorithms, templates, instances, spawns, queues, and notifier callbacks. It validates algorithm metadata, registers and unregisters algorithms, manages template-instantiated dependency trees, coordinates self-test larvals, and provides common queue and utility helpers used across the crypto subsystem.

## Important APIs / Data Structures
- Registration and removal:
  - `crypto_register_alg()`
  - `crypto_unregister_alg()`
  - `crypto_register_algs()`
  - `crypto_unregister_algs()`
- Template lifecycle:
  - `crypto_register_template()`
  - `crypto_unregister_template()`
  - `crypto_lookup_template()`
  - `crypto_register_instance()`
  - `crypto_unregister_instance()`
- Spawn management:
  - `crypto_grab_spawn()`
  - `crypto_drop_spawn()`
  - `crypto_spawn_tfm()`
  - `crypto_spawn_tfm2()`
  - `crypto_remove_spawns()`
- Notifier and reporting:
  - `crypto_alg_tested()`
  - `crypto_register_notifier()`
  - `crypto_unregister_notifier()`
- Utility helpers:
  - `crypto_check_attr_type()`
  - `crypto_attr_alg_name()`
  - `__crypto_inst_setname()`
  - `crypto_init_queue()`
  - `crypto_enqueue_request()`
  - `crypto_dequeue_request()`
  - `crypto_inc()`
  - `crypto_alg_extsize()`
  - `crypto_type_has_alg()`

## Control Flow
- `crypto_register_alg()` validates metadata, duplicates the algorithm object first if `CRYPTO_ALG_DUP_FIRST` is set, inserts the algorithm into the global list under `crypto_alg_sem`, and optionally creates a larval entry for self-testing.
- If self-tests are enabled and required, registration is deferred until `crypto_alg_tested()` marks the adult algorithm as tested; otherwise registration completes immediately through `crypto_alg_finish_registration()`.
- `crypto_remove_spawns()` performs a depth-first walk of the spawn/user graph to remove dependent instances when an algorithm is removed, while preserving dependencies needed by a replacement algorithm during registration.
- Template registration adds the template to a separate list and initializes deferred free work. Instance registration binds spawns to the instance, propagates inherited/FIPS flags, registers the instance algorithm, and links it into the template instance list.
- Spawn helpers look up matching algorithms, attach them to the parent instance, and later instantiate transforms via `crypto_spawn_tfm()` or `crypto_spawn_tfm2()`.
- `crypto_algapi_init()` runs at `late_initcall`, starts `/proc` exposure, and kicks off deferred boot-time self-tests for any remaining larvals.

## Dependencies
- Depends on the global crypto internals in `internal.h`, the module loader, workqueues, notifier chains, `/proc` helpers, and FIPS state.
- Serves almost every type frontend in this directory, including `aead.c`, `ahash.c`, `akcipher.c`, `acompress.c`, and the template implementations such as `adiantum.c`.

## Integration Points
- `algboss.c` uses the notifier hooks exposed here to create templates on demand and run tests.
- All concrete algorithms eventually register through `crypto_register_alg()` either directly or through a type-specific wrapper.
- Template constructors use attribute helpers such as `crypto_check_attr_type()` and `crypto_attr_alg_name()`.
- Generic async queue helpers are reusable by algorithm implementations outside this file.

## Risks
- The dependency graph and spawn teardown logic are intricate; mistakes can leak instances, leave dead algorithms reachable, or prematurely remove shared dependencies.
- Self-test larval handling is central to secure registration, especially in FIPS mode.
- Module signature checks can panic in FIPS mode, so this code sits on a security-critical boundary between module loading and algorithm exposure.
- Template/instance lifecycle is split across registration paths, workqueue destruction, and reference counting; refcount bugs would be severe.

## Test / Build Signals
- Built as part of `crypto_algapi.o` when `CONFIG_CRYPTO_ALGAPI2` is enabled.
- `late_initcall()` is a strong signal that ordering relative to built-in algorithm registration matters.
- `MODULE_SOFTDEP("pre: cryptomgr")` documents the expected relationship with the crypto manager.
- The presence of FIPS checks, larvals, and dependency-walk removal suggests that negative-path and concurrent-registration testing is important.
