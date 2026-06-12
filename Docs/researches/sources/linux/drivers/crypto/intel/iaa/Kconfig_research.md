# Research: sources/linux/drivers/crypto/intel/iaa/Kconfig

## Purpose
This file defines the kernel configuration interface for the Intel IAA compression accelerator crypto driver and its optional statistics support.

## Important APIs/data structures
- `config CRYPTO_DEV_IAA_CRYPTO`
  - `tristate`
  - `depends on CRYPTO_DEFLATE`
  - `depends on INTEL_IDXD`
  - help text says the module name is `iaa_crypto`
- `config CRYPTO_DEV_IAA_CRYPTO_STATS`
  - `bool`
  - `depends on CRYPTO_DEV_IAA_CRYPTO`
  - enables per-device, per-workqueue, and global statistics

These symbols are the configuration contract consumed by the Makefiles and implementation files.

## Control flow
- If `CRYPTO_DEV_IAA_CRYPTO` is not enabled, the IAA crypto driver subtree is not built.
- Enabling it requires both software deflate support and the Intel IDXD subsystem, reflecting the driver’s role as an IDXD subdriver exposing deflate compression via the crypto API.
- If `CRYPTO_DEV_IAA_CRYPTO_STATS` is enabled in addition, extra statistics code is compiled into the module.

## Dependencies
- `CRYPTO_DEFLATE`, indicating the driver plugs into the deflate compression ecosystem.
- `INTEL_IDXD`, indicating dependence on Intel Data Streaming Accelerator/IAA workqueue infrastructure.
- Standard Kconfig tristate/bool semantics.

## Integration points
- Feeds `CONFIG_CRYPTO_DEV_IAA_CRYPTO` into `drivers/crypto/intel/Makefile` and the local `iaa/Makefile`.
- Expresses that the IAA driver is exposed as a crypto API compression accelerator rather than a standalone compression subsystem.
- The stats option lines up with the implementation’s inclusion of `iaa_crypto_stats.h` and optional `iaa_crypto_stats.o`.

## Risks
- Dependency mismatches would be user-visible at config time because the symbol would disappear or refuse selection.
- The help text makes module naming part of the user-facing contract; divergence between help text and actual build output would be confusing.

## Test/build signals
- The primary build signal is whether `CONFIG_CRYPTO_DEV_IAA_CRYPTO` becomes visible/selectable and produces module `iaa_crypto`.
- Optional statistics compilation is controlled by `CONFIG_CRYPTO_DEV_IAA_CRYPTO_STATS`.
- There are no executable tests in this file.
