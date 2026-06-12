# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_heartbeat.h

## Purpose
Defines the heartbeat state structure, user-visible timer thresholds, status enum, and compile-time stubs for builds with and without debugfs/error injection.

## Important APIs/Data Structures
Declares lifecycle APIs (`adf_heartbeat_init/start/shutdown`), status/config helpers, counter revalidation, and optional `adf_heartbeat_inject_error`.

## Control Flow
Header-level control flow consists mainly of `#ifdef CONFIG_DEBUG_FS` and `#ifdef CONFIG_CRYPTO_DEV_QAT_ERROR_INJECTION` stubs that turn heartbeat operations into no-ops when the relevant features are disabled.

## Dependencies
Depends on Linux types, DMA address types through embedded structures, and external `struct adf_accel_dev`/`struct dentry` definitions.

## Integration Points
Included by init, debugfs, and injection code to share the `struct adf_heartbeat` layout and common constants.

## Risks
ABI-sensitive because several modules touch fields directly, especially debugfs. Conditional stubs can also hide missing feature wiring if callers forget that no-op behavior is legal in some builds.

## Test/Build Signals
Build signal is consistent feature-guard compilation across all heartbeat-related modules.
