# Research: sources/linux/drivers/net/ethernet/chelsio/inline_crypto/Kconfig

## Purpose

This Kconfig file defines the configuration menu for Chelsio inline crypto drivers. It gates inline crypto support behind `CHELSIO_INLINE_CRYPTO` and then exposes selectable TLS, IPsec, and kernel TLS device-offload drivers that depend on the Chelsio T4 Ethernet driver and the relevant kernel networking crypto frameworks.

## Important APIs and Data Structures

- `config CHELSIO_INLINE_CRYPTO` is a boolean umbrella option depending on `CHELSIO_T4` and defaulting to enabled when available.
- `config CRYPTO_DEV_CHELSIO_TLS` is a tristate inline TLS driver option depending on `CHELSIO_T4`, `TLS`, and `TLS_TOE`; it builds module `chtls` when selected as `m`.
- `config CHELSIO_IPSEC_INLINE` is a tristate IPsec XFRM TX crypto offload option depending on `CHELSIO_T4`, `XFRM_OFFLOAD`, and either IPv4 or IPv6 ESP offload support; it builds module `ch_ipsec`.
- `config CHELSIO_TLS_DEVICE` is a tristate kernel TLS device offload option depending on `CHELSIO_T4`, `TLS`, and `TLS_DEVICE`, and selects `CRYPTO_LIB_AES`; it builds module `ch_ktls`.

## Control Flow

Kconfig control flow is conditional. If `CHELSIO_INLINE_CRYPTO` is not enabled, none of the nested inline crypto driver options are visible. If it is enabled, each child option becomes available only when its framework dependencies are satisfied. The selected symbols are consumed by the inline crypto Makefiles to include or exclude subdirectories and module objects.

## Dependencies

The configuration depends on the Chelsio T4 network driver symbol `CHELSIO_T4`. TLS support depends on kernel TLS symbols, IPsec depends on XFRM offload and ESP offload symbols, and KTLS device offload selects the AES crypto library. The file is part of the kernel Kconfig system and has no direct C-level dependencies.

## Integration Points

- Drives `inline_crypto/Makefile` object selection through `CONFIG_CRYPTO_DEV_CHELSIO_TLS`, `CONFIG_CHELSIO_IPSEC_INLINE`, and `CONFIG_CHELSIO_TLS_DEVICE`.
- Controls whether `ch_ipsec/chcr_ipsec.c` and `ch_ktls/chcr_ktls.o` can be built.
- Exposes user-facing configuration prompts and module names for kernel configuration tools.

## Risks

- Dependency drift can cause build failures if a driver uses framework APIs that are not guaranteed by the listed symbols.
- `CHELSIO_INLINE_CRYPTO` defaults to `y`, so child prompts may appear broadly whenever `CHELSIO_T4` is enabled.
- The file mixes indentation styles in the IPsec and KTLS entries; this is cosmetic but can make future edits error-prone.
- KTLS selects `CRYPTO_LIB_AES`, while IPsec relies on crypto includes/functions through its own dependencies and Makefile include paths; missing crypto dependency coverage would surface as compile or link errors.

## Test and Build Signals

Useful signals are Kconfig visibility under `menuconfig`, successful builds for each option as built-in and module where supported, and correct omission of subdirectories when options are disabled. Configuration tests should cover `CHELSIO_T4=n`, missing TLS/XFRM dependencies, and module builds producing `chtls`, `ch_ipsec`, and `ch_ktls` as advertised.
