# Research: sources/linux/net/bluetooth/ecdh_helper.c

## Purpose
`ecdh_helper.c` wraps Linux crypto KPP ECDH operations for Bluetooth LE security code. It handles Bluetooth little-endian key formats, crypto request setup, public key generation, private key setup, and shared secret computation.

## Important APIs/data structures
The exported helper functions are `compute_ecdh_secret()`, `set_ecdh_privkey()`, `generate_ecdh_public_key()`, and `generate_ecdh_keys()`. The file uses `struct crypto_kpp`, `struct kpp_request`, `struct ecdh`, scatterlists, and `DECLARE_CRYPTO_WAIT`.

## Control flow
`set_ecdh_privkey()` either encodes a supplied 32-byte private key after byte/digit swapping or requests crypto-generated private key material by encoding an empty `struct ecdh`. `generate_ecdh_public_key()` sends a generate-public-key request and converts the returned x/y coordinates into Bluetooth's expected little-endian layout. `compute_ecdh_secret()` converts a peer public key into crypto format, computes the shared secret, then swaps the result back. `generate_ecdh_keys()` is the convenience sequence of generating/setting a private key and then generating the public key.

## Dependencies
It depends on the kernel crypto KPP API, ECDH key encoding helpers, scatterlists, crypto wait helpers, memory allocation, and sensitive memory clearing for private or derived data.

## Integration points
The functions are declared by `ecdh_helper.h` and are used by Bluetooth LE Security Manager code outside this subset. `Kconfig` selects `CRYPTO_ECDH`, and the Bluetooth Makefile always includes `ecdh_helper.o` in the core object.

## Risks
Endianness conversion is central: `swap_digits()` reverses 64-bit limbs and byte-swaps them. Any mismatch with crypto subsystem expectations or Bluetooth SMP expectations breaks pairing. Sensitive temporary buffers must be cleared on all paths. Request allocation and async completion errors must propagate accurately.

## Test/build signals
Build requires crypto KPP and ECDH support. Runtime/selftest signals include known ECDH test vectors, successful generated public keys, matching shared secrets between peers, and no memory leaks on allocation or crypto errors.
