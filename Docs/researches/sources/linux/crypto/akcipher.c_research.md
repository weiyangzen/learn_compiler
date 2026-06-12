# Research: sources/linux/crypto/akcipher.c

## Purpose
This file implements the generic public-key cipher (`akcipher`) frontend. It provides transform allocation and registration, common init/exit handling, optional sync helper wrappers for encrypt/decrypt, and lightweight reporting for the crypto registry and userspace crypto configuration.

## Important APIs / Data Structures
- `crypto_akcipher_type` is the type descriptor for allocation and registration.
- `crypto_alloc_akcipher()` and `crypto_grab_akcipher()` are the main allocation/spawn helpers.
- `crypto_register_akcipher()`, `crypto_unregister_akcipher()`, and `akcipher_register_instance()` expose registration.
- `struct crypto_akcipher_sync_data` packages the synchronous helper path, including an embedded request, wait object, SG entry, and scratch buffer.
- `crypto_akcipher_sync_encrypt()` and `crypto_akcipher_sync_decrypt()` provide convenience wrappers around async-style request APIs.

## Control Flow
- `crypto_akcipher_init_tfm()` installs an exit hook if the algorithm provides one and then invokes the algorithm-specific init callback if present.
- `crypto_register_akcipher()` fills in default `encrypt`, `decrypt`, and `set_priv_key` handlers returning `-ENOSYS` when the algorithm omitted them, then stamps the type bits and registers the base algorithm.
- The synchronous helper path allocates one object containing the request, request-private context, and a single in-place SG buffer sized to the max of source and destination lengths. It sets up a wait callback, calls the async encrypt/decrypt entry point, waits, copies out the result, and frees the buffer.
- `crypto_akcipher_sync_decrypt()` returns the resulting destination length on success, while the encrypt helper returns the underlying status code.

## Dependencies
- Uses `crypto/internal/akcipher.h` for the type contract and `internal.h` for core registry helpers.
- Depends on scatterlists, slab allocation, and the generic crypto wait/completion pattern.

## Integration Points
- Concrete public-key algorithms register through this frontend.
- Template-created public-key instances use `akcipher_register_instance()`.
- Userspace crypto reporting hooks make akcipher algorithms visible through the crypto configuration interface when enabled.

## Risks
- The sync wrapper copies data through a temporary in-place buffer, so source/destination sizing and output-length updates must be exact.
- Defaulting missing operations to `-ENOSYS` prevents null dereferences but can conceal partially implemented algorithms if callers do not validate capabilities.
- The type mask constant is narrow and specific; incorrect flag handling would break lookup or selection semantics.

## Test / Build Signals
- Built when `CONFIG_CRYPTO_AKCIPHER2` is enabled.
- Module metadata identifies it as the generic public-key cipher type.
- Exported sync helpers are a signal that some callers prefer synchronous convenience over raw request orchestration.
