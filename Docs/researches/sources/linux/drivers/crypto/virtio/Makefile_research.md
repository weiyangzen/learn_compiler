# Research: sources/linux/drivers/crypto/virtio/Makefile

## Purpose
Defines how the VirtIO crypto driver is linked from its component objects when `CONFIG_CRYPTO_DEV_VIRTIO` is enabled.

## Important APIs/data structures
- `obj-$(CONFIG_CRYPTO_DEV_VIRTIO) += virtio_crypto.o`
- `virtio_crypto-objs := virtio_crypto_skcipher_algs.o virtio_crypto_akcipher_algs.o virtio_crypto_mgr.o virtio_crypto_core.o`

## Control flow
This file controls build composition rather than runtime behavior. If the Kconfig symbol is enabled, the four listed implementation objects are linked into the single `virtio_crypto` module/object. Runtime behavior then flows through the linked driver pieces: core probing, device management, skcipher registration, and akcipher registration.

## Dependencies
- Depends indirectly on `CRYPTO_DEV_VIRTIO` from the adjacent Kconfig.
- Pulls together the runtime pieces that rely on VirtIO, crypto-engine, and crypto API support.

## Integration points
- Couples the manager and core lifecycle code with the algorithm registration units.
- Establishes that there is no separate AEAD object in this subset; the feature set comes entirely from the four listed sources.

## Risks
- Build composition exposes the actual supported surface: only the objects listed here can contribute features, so expectations of additional algorithms would be incorrect.
- Any symbol mismatch across these files fails link-time rather than compile-time within a single source unit.

## Test/build signals
- Successful generation of `virtio_crypto.o` is the main build signal.
- Link errors would reveal missing exports between manager/core/algorithm files.
