# Research: sources/linux/include/linux/ras.h

## Purpose
This header exposes reliability, availability, and serviceability interfaces for error logging, debugfs consumers, corrected-error collection, AMD address translation, and ARM MPIDR-to-logical CPU mapping.

## Important APIs/data structures
Debugfs-related APIs are `ras_userspace_consumers`, `ras_debugfs_init`, and `ras_add_daemon_trace` with stubs when debugfs is disabled. `parse_cec_param()` is declared under `CONFIG_RAS_CEC`. `log_non_standard_event()` and `log_arm_hw_error()` report CPER/RAS errors when `CONFIG_RAS` is enabled. `struct atl_err` carries AMD address translation inputs. AMD ATL APIs include decoder registration, unregister, DRAM row retirement, and UMC MCA to system address conversion. `GET_LOGICAL_INDEX()` maps ARM MPIDR values on ARM/ARM64 and returns `-EINVAL` elsewhere.

## Control flow
RAS-capable subsystems detect errors, package CPER or platform-specific details, and call logging helpers. AMD error paths may translate hardware addresses and retire rows. Debugfs consumers and daemon tracing are conditionally initialized.

## Dependencies
It includes architecture errno, UUID, and CPER definitions. ARM builds include `asm/smp_plat.h`. Behavior is gated by `CONFIG_DEBUG_FS`, `CONFIG_RAS_CEC`, `CONFIG_RAS`, `CONFIG_AMD_ATL`, and ARM architecture defines.

## Integration points
The header integrates firmware error records, EDAC/MCE-style error handling, debugfs observability, AMD memory error handling, and ARM processor error reporting.

## Risks
Disabled configurations compile to stubs, so logging or address translation silently disappears. `amd_convert_umc_mca_addr_to_sys_addr()` returns an unsigned long but uses `-EINVAL` as an error sentinel, so callers must handle that convention carefully.

## Test/build signals
Build signals include RAS-enabled and stub-only configurations. Runtime signals include CPER event logging, ARM hardware error logging, debugfs RAS files, AMD ATL decoder registration, address conversion, and row retirement paths.
