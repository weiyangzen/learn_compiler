# Research: sources/linux/drivers/ras/ras.c

## Purpose
`ras.c` initializes core RAS infrastructure, exports RAS tracepoints, logs CPER-derived events, handles the `ras=` boot parameter, and provides the optional AMD ATL decoder hook used to translate UMC MCA addresses.

## Important APIs/Data Structures
- AMD ATL hook APIs under `CONFIG_AMD_ATL`: `amd_atl_register_decoder()`, `amd_atl_unregister_decoder()`, and `amd_convert_umc_mca_addr_to_sys_addr()`.
- Event logging APIs: `log_non_standard_event()` and `log_arm_hw_error()`.
- Tracepoint definitions are enabled with `CREATE_TRACE_POINTS` for `<ras/ras_event.h>`.
- Init path: `ras_init()` calls `ras_debugfs_init()` and `ras_add_daemon_trace()`.

## Control Flow
During subsystem initialization, RAS creates debugfs support. `parse_ras_param()` forwards boot-parameter parsing to CEC when configured. For AMD ATL, a global function pointer is set by ATL registration and used by `amd_convert_umc_mca_addr_to_sys_addr()`; if absent, conversion returns `-EINVAL`.

`log_non_standard_event()` directly emits the non-standard tracepoint. `log_arm_hw_error()` computes processor error info, context, and vendor-specific payload lengths from an ARM CPER section, corrects negative vendor length to zero with firmware-bug warnings, maps MPIDR to a logical CPU if possible, and emits `trace_arm_event()`.

## Dependencies
This file depends on Linux init, UUID/GUID, RAS tracepoint definitions, CPER ARM structures, debugfs initialization functions, and optional AMD ATL definitions.

## Integration Points
`umc.c` registers through the AMD ATL hook elsewhere in the ATL module, while `fmpm.c` relies on the exported converter. ACPI extlog and machine-check users consume exported tracepoints. CEC boot-parameter handling is chained through this file.

## Risks
The AMD decoder pointer is global and can be unset by module unload/testing, so callers must handle `-EINVAL`. ARM CPER parsing trusts section counts and lengths but guards against negative vendor payload length. Debugfs init return propagates from `ras_add_daemon_trace()`, so debugfs file creation can affect subsystem init status.

## Test/Build Signals
Build coverage includes tracepoint generation and optional `CONFIG_AMD_ATL`, `CONFIG_ACPI_EXTLOG`, and `CONFIG_RAS_CEC` paths. Runtime signals include exported RAS tracepoints, `/sys/kernel/debug/ras/daemon_active`, and successful AMD MCA address conversion after ATL registers its decoder.
