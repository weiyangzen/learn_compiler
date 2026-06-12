# Research: sources/linux/crypto/pcrypt.c

## Purpose
Implements `pcrypt`, a parallel AEAD wrapper that offloads encryption and decryption requests onto the kernel padata framework. It is designed to improve throughput by parallelizing independent crypto work while preserving request completion ordering through a serial callback stage.

## Important APIs/data structures
`struct pcrypt_instance_ctx` stores the spawned child AEAD plus separate padata shells for encryption and decryption and a transform counter used to spread callbacks across CPUs. `struct pcrypt_aead_ctx` keeps the instantiated child transform and selected callback CPU. Request choreography uses `struct pcrypt_request` and `struct padata_priv` from `<crypto/pcrypt.h>`. Key entry points are `pcrypt_aead_encrypt()`, `pcrypt_aead_decrypt()`, `pcrypt_aead_done()`, `pcrypt_create_aead()`, and the module-level padata initialization helpers.

## Control flow
At module init the code creates global padata instances for encrypt and decrypt and publishes them in sysfs. Per-template creation grabs a child AEAD and allocates padata shells. A request is cloned into an embedded child request, its completion callback is rewritten to `pcrypt_aead_done()`, and `padata_do_parallel()` schedules either `pcrypt_aead_enc()` or `pcrypt_aead_dec()` on a worker CPU. When the child crypto operation finishes, the wrapper stores the status in `padata->info` and hands the request to the serial stage, which completes the original AEAD request in-order. If padata is busy, the wrapper falls back to direct child execution.

## Dependencies
Depends on the internal AEAD template API, the padata parallelization framework, sysfs `kset` support, and the `pcrypt` request structures. It also needs a concrete child AEAD algorithm and stable online CPU information to distribute callback ownership.

## Integration points
This template sits between high-level AEAD users and any child AEAD implementation they select. It integrates with padata for parallel work scheduling, exposes template and sysfs state for administration, and preserves normal AEAD request semantics so callers do not need padata-specific code.

## Risks
Parallel wrappers are sensitive to callback ownership, request lifetime, and CPU hotplug behavior. Incorrect request-context sizing or padata-shell setup would cause hard-to-debug races. The direct-execution fallback on `-EBUSY` is valuable for robustness but means observed performance can vary with system load, and any child AEAD that is not safe for the chosen request flags could surface latent issues here.

## Test/build signals
Strong signals include successful creation of the encrypt/decrypt padata instances and sysfs nodes, clean registration of the template, and successful request completion through both parallel and fallback paths. Throughput tests that submit many independent AEAD requests are the most meaningful runtime validation, because they exercise the parallel scheduling design instead of only functional correctness.
