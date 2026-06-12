# Research: sources/linux/drivers/i2c/busses/i2c-designware-baytrail.c

## Purpose
This file implements the Intel BayTrail-specific semaphore hook for DesignWare I2C controllers shared with the SoC PUNIT. It does not register an adapter itself; it only detects ACPI-described sharing and installs IOSF mailbox lock callbacks into the shared DesignWare state.

## Important APIs/Data Structures
The single exported function is `i2c_dw_baytrail_probe_lock_support(struct dw_i2c_dev *dev)`. It evaluates ACPI method `_SEM`, checks IOSF MBI availability, then assigns `dev->acquire_lock`, `dev->release_lock`, and `dev->shared_with_punit`.

## Control Flow
The function rejects missing device state, missing ACPI handle, missing `_SEM`, false `_SEM` value, or unavailable IOSF MBI. On success it logs that the I2C bus is managed by PUNIT and sets `iosf_mbi_block_punit_i2c_access`/`iosf_mbi_unblock_punit_i2c_access` as the DesignWare lock callbacks.

## Dependencies
It depends on ACPI, IOSF MBI support, I2C core types, and `struct dw_i2c_dev` from `i2c-designware-core.h`. It is conditionally called from the platform DesignWare semaphore callback table when `CONFIG_I2C_DESIGNWARE_BAYTRAIL` is enabled.

## Integration Points
The platform driver probes this helper before clock and adapter registration. Once installed, common DesignWare functions call `i2c_dw_acquire_lock()`/`i2c_dw_release_lock()` around hardware register access, and runtime PM treats `shared_with_punit` as a special case that should not disable shared resources.

## Risks
The hook depends on firmware `_SEM` semantics and IOSF availability. If firmware omits `_SEM`, the driver proceeds without the lock. If `_SEM` is true but IOSF MBI is not ready, probe defers. Incorrect sharing detection can lead to host/PUNIT contention or unnecessary runtime PM retention.

## Test/Build Signals
Build requires BayTrail DesignWare support and IOSF MBI symbols. Runtime signals are `_SEM` evaluation, probe deferral until IOSF is ready, and the info log "I2C bus managed by PUNIT" on successful callback installation.
