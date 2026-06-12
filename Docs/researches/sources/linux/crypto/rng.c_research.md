# Research: sources/linux/crypto/rng.c

## Purpose
Implements the Crypto API RNG type infrastructure, including registration helpers, allocation helpers, proc/netlink reporting, a default `stdrng` instance, and convenience reseeding through the generic RNG interface.

## Important APIs/data structures
Key exported functions are `crypto_rng_reset()`, `crypto_alloc_rng()`, `__crypto_stdrng_get_bytes()`, `crypto_del_default_rng()`, `crypto_register_rng()`, and the batched register/unregister helpers. The file defines the RNG `crypto_type` descriptor and keeps a global default RNG plus a mutex-protected reference count in `crypto_default_rng`, `crypto_default_rng_lock`, and `crypto_default_rng_refcnt`.

## Control flow
A caller can allocate an RNG transform directly or use `__crypto_stdrng_get_bytes()`, which lazily instantiates `stdrng`, reseeds it if needed, and grabs bytes under the default-RNG lock/refcount discipline. `crypto_rng_reset()` either uses a caller-supplied seed or allocates one with `get_random_bytes_wait()`. Registration helpers stamp the right type information onto `struct rng_alg`, install a no-op entropy setter when an algorithm does not provide one, and hand the result to the generic algorithm registry.

## Dependencies
Depends on the internal RNG API, generic crypto registration, procfs/netlink reporting support, the kernel random subsystem, and the crypto internal header for shared registry state. It assumes concrete RNG algorithms implement `seed()` and `generate()` style callbacks behind the `rng_alg` interface.

## Integration points
Every RNG provider in the crypto subsystem uses this file's type registration path. The default RNG helpers also make this infrastructure visible to generic code that just needs secure bytes without managing a transform explicitly. Reporting hooks feed `/proc/crypto` and the userspace crypto netlink interface.

## Risks
The default RNG is global state, so lifetime management and lock discipline matter. Inability to reseed `stdrng` or incorrect reference counting would affect any caller using the convenience API. The helper also constrains acceptable seed sizes and silently substitutes a do-nothing `set_ent` callback when algorithms omit one, which is convenient but can hide incomplete entropy-handling implementations.

## Test/build signals
Build signals include successful export of the RNG type and reporting hooks. Runtime validation covers allocating and reseeding named RNGs, retrieving bytes from `stdrng`, and clean deletion of the default RNG only when no references remain.
