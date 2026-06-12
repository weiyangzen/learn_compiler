# Research: sources/linux/drivers/crypto/atmel-ecc.c

## Purpose
Implements a Microchip/Atmel secure-element-backed ECDH driver over I2C. It exposes `ecdh-nist-p256` through the kernel KPP interface, uses the secure element to generate/store private keys and compute shared secrets, and falls back to software for unsupported curves or caller-supplied private keys.

## Important APIs/Data Structures
- `struct atmel_ecdh_ctx`: per-transform state with bound I2C client, software fallback KPP transform, cached public key, curve id, and `do_fallback` flag.
- `driver_data`: global list of probed I2C clients plus a spinlock for load-balancing transforms across devices.
- `atmel_ecdh_set_secret()`: interprets `struct ecdh` parameters, either programs the secure element to generate a private key or switches to software fallback when `params.key_size` is non-zero.
- `atmel_ecdh_generate_public_key()` and `atmel_ecdh_compute_shared_secret()`: KPP request entry points for returning the cached public key or enqueueing an asynchronous ECDH device transaction.
- `atmel_ecdh_done()`: completion callback that copies the shared secret from the I2C response into the destination scatterlist.
- `atmel_ecc_i2c_client_alloc()/free()`: choose the least-loaded probed secure element and maintain per-client transform counts.
- `atmel_ecc_probe()/remove()`: bind the shared I2C transport helper and register/unregister the KPP algorithm.

## Control Flow
Module init seeds the global client list and registers the I2C driver. Probe first calls `atmel_i2c_probe()` to validate transport assumptions, then adds the client to the global list and registers `atmel-ecdh`. Transform initialization grabs the least-loaded client and allocates a software fallback KPP transform with the same algorithm name. `set_secret()` decodes the ECDH key blob; when the caller supplies no private key bytes, it issues a `GenKey` command to the secure element, stores the returned public key, and keeps `do_fallback` false. If the caller provides key material, the driver delegates all operations to the software fallback. `generate_public_key()` either copies the cached device-generated public key to the destination scatterlist or forwards to the fallback transform. `compute_shared_secret()` validates peer public-key length, builds an `atmel_i2c_work_data`, initializes the ECDH command packet, and queues it on the shared workqueue. Completion copies the 32-byte shared secret from the response buffer and finalizes the request. Remove unregisters the algorithm and deletes the client from the global list, but warns loudly if transforms are still active.

## Dependencies
- Kernel KPP and ECDH interfaces.
- Shared I2C command layer from `atmel-i2c.h` / `atmel-i2c.c`.
- Secure element protocol assumptions: only NIST P-256 and slot `DATA_SLOT_2` are supported in hardware.
- Generic software KPP implementation for fallback behavior.

## Integration Points
- Registers `cra_name = "ecdh-nist-p256"` / `cra_driver_name = "atmel-ecdh"` into the crypto API.
- Shares the transport queue and probing logic with the `atmel-i2c` helper module rather than driving I2C directly.
- Supports multiple secure elements by choosing the least-loaded client from the global list.

## Risks
- The hardware path only supports device-generated private keys; any caller expecting imported private-key hardware execution will silently use software instead.
- The driver caches the generated public key in transform context and documents that callers must not race `set_secret()` with active operations.
- Remove cannot prevent unbind while transforms are active; the code explicitly warns that memory corruption is possible if teardown happens while `tfm_count` is non-zero.

## Test/Build Signals
- Build signals include successful compilation with KPP, ECDH, and I2C crypto helper support.
- Runtime signals include `/proc/crypto` registration of `atmel-ecdh`, successful `GenKey` and `ECDH` I2C command execution, and correct shared-secret sizing.
- Failure signals include I2C binding errors, invalid peer public-key length, or the emergency remove-time warning about active transforms.
