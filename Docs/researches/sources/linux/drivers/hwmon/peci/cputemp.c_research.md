# Research: sources/linux/drivers/hwmon/peci/cputemp.c

## Purpose
This auxiliary-bus hwmon driver exposes Intel CPU package, DTS margin, thermal target, throttle, Tjmax, and per-core temperatures over PECI.

## Important APIs/Data Structures
- `struct peci_cputemp` stores the parent `peci_device`, hwmon name, CPU-generation metadata, target/die/DTS/core sensor caches, generated core labels, and `core_mask`.
- `struct cpu_info` provides the RESOLVED_CORES register location, minimum PECI revision, and the thermal-margin conversion function for a CPU generation.
- `update_temp_target()`, `get_die_temp()`, `get_dts()`, and `get_core_temp()` read PECI PCS registers and convert fixed-point thermal margins to millidegrees.
- `peci_cputemp_ops` implements hwmon visibility, string labels, and reads.
- The auxiliary ID table maps `peci_cpu.cputemp.*` names to Haswell/Broadwell, Skylake, Ice Lake, Sapphire Rapids, and Emerald Rapids metadata.

## Control Flow
Probe allocates driver state, derives a socket-specific name, validates the PECI revision as a warning-only sanity check, calls `check_resolved_cores()` to discover per-core channels, and registers a hwmon device with channel info. Sysfs reads enter `cputemp_read()`, dispatch by channel and attribute, refresh cached data with `common.h` helpers when stale, and return millidegree values. Per-core channels are visible only when their bit is present in `core_mask`; package target channels are always visible.

## Dependencies
- Uses the auxiliary bus, PECI core, PECI CPU helper APIs, hwmon-with-info registration, bitmaps, bitfields, jiffies, and `linux/units.h`.
- Depends on `common.h` for update throttling and cached sensor state.
- Uses `peci_temp_read()`, `peci_pcs_read()`, `peci_pci_local_read()`, and `peci_ep_pci_local_read()` for CPU model-specific register access.

## Integration Points
- Bound by auxiliary devices created by the PECI CPU layer.
- Exposes hwmon temp labels `Die`, `DTS`, `Tcontrol`, `Tthrottle`, `Tjmax`, and generated `Core N` labels.
- Imports the `PECI_CPU` namespace and is selected by `SENSORS_PECI_CPUTEMP`.

## Risks
- Per-core discovery is non-critical; failures hide core channels but still expose package-level sensors.
- Fixed-point formats differ by generation, so the wrong `cpu_info` mapping would mis-scale DTS readings.
- `dts_valid()` filters PECI sensor error encodings; unrecognized hardware behavior could surface as `-EIO` reads.
- RESOLVED_CORES locations are hard-coded per generation and require updates for new CPU families.

## Test/Build Signals
- Build with `CONFIG_SENSORS_PECI_CPUTEMP` and `CONFIG_PECI_CPU` should produce `peci-cputemp`.
- Runtime signals include auxiliary-device binding, socket-specific hwmon names, stable package temperature channels, optional core channels when RESOLVED_CORES succeeds, and PECI reads cached for about one second.
