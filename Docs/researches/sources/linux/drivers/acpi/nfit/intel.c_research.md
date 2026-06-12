# Research: sources/linux/drivers/acpi/nfit/intel.c

## Purpose
`intel.c` layers Intel-specific NVDIMM functionality on top of the generic NFIT core. It implements Intel security commands, DIMM firmware-activation commands, and bus-wide firmware-activation orchestration, then exposes those behaviors through libnvdimm operation tables.

## Important APIs/Data Structures
The file exports three operation tables consumed by the core: `intel_security_ops`, `intel_fw_ops`, and `intel_bus_fw_ops`.

Important helper entry points are `intel_fwa_supported()`, `intel_security_flags()`, `intel_security_freeze()`, `intel_security_change_key()`, `intel_security_disable()`, `intel_bus_fwa_state()`, `intel_bus_fwa_activate()`, `intel_fwa_state()`, `intel_fwa_result()`, and `intel_fwa_arm()`.

The implementation relies on `struct nfit_mem` and `struct acpi_nfit_desc` state from `nfit.h`, plus the packed Intel DSM payloads declared in `intel.h`.

## Control Flow
The security path begins by checking the per-DIMM DSM mask recorded during NFIT enumeration. Each operation then builds an `nd_cmd_pkg` wrapper, invokes `nvdimm_ctl(..., ND_CMD_CALL, ...)`, and maps Intel firmware status values onto Linux errors or `NVDIMM_SECURITY_*` flags.

`intel_security_flags()` is the central query path. It short-circuits during overwrite, issues `GET_SECURITY_STATE`, and maps Intel state bits to the generic unlocked/locked/frozen/disabled model expected by libnvdimm.

Firmware activation is split between bus and DIMM views. Bus state queries use `intel_bus_fwa_businfo()` and cache state/capability in `acpi_nfit_desc`. DIMM state queries use `intel_fwa_dimminfo()` and cache both activation state and per-DIMM result in `struct nfit_mem`.

Activation has an invalidation model instead of heavy locking: bus activation increments `acpi_desc->fwa_count`, and DIMM state caches are considered stale when their local count no longer matches the bus count.

`intel_fwa_arm()` validates the current state, invalidates cached bus/DIMM activation state, and sends the arm/disarm command. `intel_bus_fwa_activate()` checks that the bus is armed, selects whether the platform should force I/O idle, sends the bus-level activate command, and invalidates cached state for later refresh.

## Dependencies
The file depends on `libnvdimm` command transport, the NFIT core’s `nfit_mem`/`acpi_nfit_desc` state, and Intel DSM command encodings from `intel.h`.

It also relies on kernel configuration for some capabilities: unlock/erase/overwrite helpers are only compiled on `CONFIG_X86`.

## Integration Points
`core.c` decides whether to expose these ops based on the detected DSM masks and family IDs. When Intel capabilities are present, the generic nvdimm objects acquire security methods, per-DIMM firmware-activation methods, and optional bus-wide activation support.

The `firmware_activate_noidle` device attribute in this file is attached through the NFIT core sysfs group and changes the policy for bus-level activation.

## Risks
The main risk is status interpretation drift: Intel firmware reuses numeric status codes across different commands, and the Linux mapping here assumes those semantics stay stable.

The caching model is deliberately lightweight. It avoids taking `init_mutex` in activation contexts, but stale state is possible until the next explicit refresh.

Platform differences matter. Some security operations are not supported on all devices, and some are suppressed entirely on non-x86 builds.

## Test/Build Signals
The file provides no standalone tests. Its build signal is that the exported ops tables satisfy the generic libnvdimm callback contracts and compile against the packed payloads in `intel.h`.

Runtime signals include successful `ND_CMD_CALL` completions, consistent `firmware_activate_noidle` sysfs behavior, and sane transitions between `NVDIMM_FWA_*` states/results after arm and activate operations.
