# Research: sources/linux/drivers/net/wireless/ath/ath11k/spectral.h

## Purpose

`spectral.h` declares the public ath11k spectral scan interface and per-radio spectral state. It also provides no-op inline implementations when spectral support is not compiled.

## Important APIs/Data Structures

- `enum ath11k_spectral_mode` defines `ATH11K_SPECTRAL_DISABLED`, `ATH11K_SPECTRAL_BACKGROUND`, and `ATH11K_SPECTRAL_MANUAL`.
- `struct ath11k_spectral` stores the direct buffer ring, spinlock, relayfs channel, debugfs dentries, current mode, requested scan count, FFT size, enable state, and primary-fragment tracking.
- Enabled-build declarations include `ath11k_spectral_init()`, `ath11k_spectral_deinit()`, `ath11k_spectral_vif_stop()`, `ath11k_spectral_reset_buffer()`, `ath11k_spectral_get_mode()`, and `ath11k_spectral_get_dbring()`.
- Disabled-build inline stubs return success, disabled mode, or `NULL` as appropriate.

## Control Flow

The header determines compile-time control flow through `CONFIG_ATH11K_SPECTRAL`. With the option enabled, callers link to the implementation in `spectral.c`. Without it, callers still compile but spectral operations become inert.

## Dependencies

The header includes `../spectral_common.h` for common sample types and `dbring.h` for the direct-buffer ring. It relies on ath11k core type declarations such as `struct ath11k`, `struct ath11k_base`, and `struct ath11k_vif` being available through surrounding includes in consumers.

## Integration Points

`struct ath11k_spectral` is embedded in per-radio ath11k state. The declared functions integrate spectral lifecycle with device initialization, teardown, vdev stop handling, debugfs/relayfs reset, and direct-buffer consumers that need the spectral ring.

## Risks

Compile-time stubs make disabled spectral support silent: callers must not assume that a successful return means hardware spectral functionality exists. State fields are protected by different locks, so users of the structure must respect the locking model documented and enforced by the implementation.

## Test/Build Signals

Build signals should cover both `CONFIG_ATH11K_SPECTRAL=y/m` and disabled configurations. Runtime signals for enabled builds include initialized `rx_ring`, non-NULL relay/debugfs dentries, and mode transitions. Disabled builds should compile callers cleanly and report disabled mode without attempting ring or WMI work.
