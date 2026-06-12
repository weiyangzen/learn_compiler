# Research: sources/linux/crypto/proc.c

## Purpose
Implements the `/proc/crypto` seq-file view for the kernel crypto subsystem. It walks the global algorithm registry under read locking and renders per-algorithm metadata such as names, module, priority, reference count, selftest status, and type-specific fields.

## Important APIs/data structures
The core elements are the seq callbacks `c_start()`, `c_next()`, `c_stop()`, and `c_show()`, bound together in `crypto_seq_ops`. The implementation depends on the global `crypto_alg_list` and `crypto_alg_sem` declared in the crypto internal header, and it inspects `struct crypto_alg` fields plus optional type-specific `show` methods.

## Control flow
Opening `/proc/crypto` triggers the seq iterator, which acquires `crypto_alg_sem` in `c_start()`, advances through the global algorithm list with `seq_list_start()` and `seq_list_next()`, and releases the lock in `c_stop()`. `c_show()` prints common metadata for each entry, emits FIPS status when relevant, and then either delegates to the algorithm type's custom `show` hook or falls back to a minimal switch on the algorithm type mask. Module-style init and exit helpers create and remove the proc entry.

## Dependencies
Depends on procfs, seq_file, the crypto internal registry structures, module metadata helpers, and FIPS status plumbing. It does not implement crypto itself, but it is tightly coupled to how algorithm types expose reporting callbacks.

## Integration points
This file is the user-visible inspection surface for the crypto subsystem. Every registered algorithm can appear here, and types such as lskcipher, rng, or scomp can extend the output by providing their own `show` method. Operational tooling and debugging often rely on this proc entry rather than direct kernel instrumentation.

## Risks
The main risks are stale or incomplete reporting when new algorithm types are added without `show` hooks, and lock-order or lifetime issues while iterating the registry. Because it prints state from live objects, any mismatch between registration flags and actual algorithm behavior can mislead operators even if the crypto path itself still works.

## Test/build signals
Build-time success requires the procfs and seq_file hooks to compile against the crypto registry internals. Runtime validation is a readable `/proc/crypto` listing that shows expected algorithms, correct selftest/fips flags, and no lockdep or iteration warnings while algorithms are registered and unregistered.
