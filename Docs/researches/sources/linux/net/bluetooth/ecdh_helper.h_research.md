# Research: sources/linux/net/bluetooth/ecdh_helper.h

## Purpose
`ecdh_helper.h` declares the Bluetooth ECDH helper functions implemented in `ecdh_helper.c`.

## Important APIs/data structures
The header exposes `compute_ecdh_secret()`, `set_ecdh_privkey()`, `generate_ecdh_public_key()`, and `generate_ecdh_keys()`. All operate on a caller-supplied `struct crypto_kpp *` transform and fixed-size Bluetooth key buffers.

## Control flow
The header has no execution flow. It encodes the intended call sequence: set or generate a private key, generate a public key, and compute a shared secret from a peer public key.

## Dependencies
It includes `<crypto/kpp.h>` and `<linux/types.h>`, making the crypto transform type and `u8` buffers available to callers.

## Integration points
Bluetooth LE pairing code can include this header to avoid direct crypto KPP request setup. The parent Bluetooth Kconfig selects ECDH crypto support, and the Makefile links `ecdh_helper.o` into the Bluetooth core.

## Risks
The function prototypes use fixed array sizes in parameter declarations for documentation and static checking, but callers still pass pointers. Callers must provide valid 32-byte and 64-byte buffers and must manage the lifetime of the crypto transform.

## Test/build signals
Build success confirms callers see crypto types. Functional validation should use ECDH known-answer tests and pairing flows that exercise generated and supplied private keys.
