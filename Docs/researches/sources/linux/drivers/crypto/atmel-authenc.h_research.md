# Research: sources/linux/drivers/crypto/atmel-authenc.h

## Purpose
Declares the narrow cross-driver API that lets the Atmel AES driver borrow HMAC services from the Atmel SHA driver to implement authenc AEAD modes when `CONFIG_CRYPTO_DEV_ATMEL_AUTHENC` is enabled.

## Important APIs/Data Structures
- Forward declarations for `struct atmel_aes_dev` and opaque `struct atmel_sha_authenc_ctx`.
- `typedef int (*atmel_aes_authenc_fn_t)(struct atmel_aes_dev *, int, bool)`: callback signature used by SHA helper routines to resume AES-side state machines.
- Readiness and sizing helpers: `atmel_sha_authenc_is_ready()` and `atmel_sha_authenc_get_reqsize()`.
- Lifecycle and keying helpers: `atmel_sha_authenc_spawn()`, `atmel_sha_authenc_free()`, `atmel_sha_authenc_setkey()`.
- Request-stage helpers: `atmel_sha_authenc_schedule()`, `atmel_sha_authenc_init()`, `atmel_sha_authenc_final()`, and `atmel_sha_authenc_abort()`.

## Control Flow
This header contains no executable flow. It defines the contract used in `atmel-aes.c`: allocate an opaque SHA-side authenc context, schedule ownership of the SHA device, initialize HMAC over associated data, finalize the digest after AES data movement, and abort SHA-side work if AES fails mid-flight.

## Dependencies
- Enabled only when `CONFIG_CRYPTO_DEV_ATMEL_AUTHENC` is on.
- Includes authenc and SHA digest headers plus `atmel-sha-regs.h` for mode flags.
- Implemented by exported symbols in `atmel-sha.c` and consumed by `atmel-aes.c`.

## Integration Points
- This header is the sole formal interface between the AES and SHA drivers in this subset.
- It lets AES authenc support remain optional and defer probing if the SHA helper is not ready.
- The callback type carries both error state and async/sync completion mode back into the AES request state machine.

## Risks
- Because the main context type is opaque, callers depend completely on the sequencing contract of the exported functions; misuse can strand SHA ownership or double-complete an AEAD request.
- Any signature or request-size change must stay synchronized between `atmel-aes.c` and `atmel-sha.c`.

## Test/Build Signals
- Compile-time signals come from successful symbol resolution only when authenc support is enabled.
- Runtime signals are indirect through successful registration and execution of `authenc(hmac(sha*),cbc(aes))` algorithms and clean abort behavior on mid-request failures.
