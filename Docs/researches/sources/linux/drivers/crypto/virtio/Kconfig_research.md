# Research: sources/linux/drivers/crypto/virtio/Kconfig

## Purpose
Declares the build-time configuration entry for the VirtIO crypto driver and pulls in the crypto subsystems that the implementation requires.

## Important APIs/data structures
- `config CRYPTO_DEV_VIRTIO`: tristate option controlling whether the driver is built.
- `select` clauses for `CRYPTO_AEAD`, `CRYPTO_AKCIPHER2`, `CRYPTO_SKCIPHER`, `CRYPTO_ENGINE`, `CRYPTO_RSA`, and `MPILIB`.

## Control flow
At Kconfig time, enabling `CRYPTO_DEV_VIRTIO` makes the VirtIO crypto driver eligible for compilation and ensures the dependent crypto frameworks are present. The file does not define runtime control flow, but it gates whether the core driver, symmetric-cipher support, and RSA support are compiled at all.

## Dependencies
- Depends on `VIRTIO`.
- Selects the Linux crypto engine and both symmetric/asymmetric crypto framework pieces needed by the implementation files.

## Integration points
- Consumed by the adjacent `Makefile`, which builds `virtio_crypto.o` when this symbol is enabled.
- Matches the runtime behavior in `virtio_crypto_core.c`, `virtio_crypto_skcipher_algs.c`, and `virtio_crypto_akcipher_algs.c`.

## Risks
- The Kconfig help text is broad, but the implementation only registers skcipher CBC(AES) and RSA-based akcipher support from the listed files.
- `select` pulls in substantial crypto infrastructure automatically, so minimal build configurations may gain more code than expected.

## Test/build signals
- Primary signal is Kconfig resolution: successful enablement exposes the driver in build output as module `virtio_crypto`.
- No direct tests are defined here; build success plus module presence are the relevant signals.
