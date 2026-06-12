# Research: sources/linux/crypto/kpp.c

## Purpose
- Implements the crypto core frontend for key-agreement protocol primitives (KPP), analogous to how other files implement shash, skcipher, or aead frontends.
- It gives the crypto registry a `CRYPTO_ALG_TYPE_KPP` type object, allocation helpers, reporting hooks, and registration wrappers for KPP algorithms and instances.

## Important APIs/Data Structures
- Important pieces are the frontend descriptor `crypto_kpp_type`, the public helpers `crypto_alloc_kpp()`, `crypto_grab_kpp()`, `crypto_has_kpp()`, `crypto_register_kpp()`, `crypto_unregister_kpp()`, and `kpp_register_instance()`.
- Local support callbacks include procfs/netlink reporting (`crypto_kpp_show()` / `crypto_kpp_report()`), transform lifecycle hooks (`crypto_kpp_init_tfm()` / `crypto_kpp_exit_tfm()`), and `kpp_prepare_alg()` for normalizing algorithm flags and type metadata.

## Control Flow
- Frontend allocation routes through `crypto_alloc_tfm()` using `crypto_kpp_type`, which in turn ensures KPP-specific init/exit callbacks wrap any algorithm-provided `init`/`exit` hooks.
- Registration paths prepare the algorithm type bits, then delegate to the generic crypto registration layer; template instances additionally require a valid `free` method before `crypto_register_instance()` is called.

## Dependencies
- Depends on the local crypto core internals from `internal.h`, netlink reporting support, procfs formatting, and `<crypto/internal/kpp.h>` for KPP-specific structures.
- The file does not implement any actual Diffie-Hellman/ECDH logic itself; all protocol-specific behavior lives in separately registered `struct kpp_alg` providers.

## Integration Points
- Acts as the core integration point that lets KPP algorithms participate in the same lookup/allocation/template ecosystem as the rest of the crypto subsystem.
- Its report/show helpers allow KPP algorithms to appear correctly in `/proc/crypto` and the crypto userspace netlink reporting interface.

## Risks
- As a shared frontend, mistakes here would affect all KPP algorithms at once, particularly around transform lifecycle and type-bit normalization.
- The registration wrappers assume providers populate required method tables correctly; missing provider cleanup or bad init/exit behavior is not deeply validated here beyond a `WARN_ON(!inst->free)` for instances.

## Test/Build Signals
- Successful compilation and export of the KPP helpers, plus successful registration of actual KPP providers elsewhere, are the main build/runtime signals.
- There are no embedded tests in this file; confidence comes from KPP algorithms being allocatable, visible in proc/netlink reports, and functioning through the generic API.
