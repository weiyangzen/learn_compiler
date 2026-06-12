# Research: sources/linux/drivers/powercap/intel_rapl_common.c

## Purpose
This file is the shared Intel RAPL implementation used by concrete RAPL transports such as MSR and TPMI. It turns backend register callbacks and per-platform primitive tables into powercap zones, sysfs constraints, unit conversion, package/domain discovery, optional perf PMU exposure, and package lifetime management.

## Important APIs/Data Structures
Key exported APIs include `rapl_default_check_unit()`, `rapl_default_set_floor_freq()`, `rapl_default_compute_time_window()`, `rapl_add_package()`, `rapl_remove_package()`, `rapl_find_package_domain()`, and PMU helpers when perf events are enabled. Central structures are `struct rapl_package`, `struct rapl_domain`, `struct rapl_if_priv`, `struct rapl_primitive_info`, and `struct rapl_defaults` from `linux/intel_rapl.h`. The file maps powercap constraint indexes to real RAPL power limits with `contraint_to_pl()` and exports powercap callbacks through `zone_ops` and `constraint_ops`.

## Control Flow
Backend drivers supply a `rapl_if_priv`, then call package add/remove helpers. Package creation validates callbacks, detects domains by reading energy status registers, initializes each `rapl_domain`, obtains unit scaling, detects locked or missing power limits, registers the package powercap zone, then registers child zones. Reads and writes flow through `rapl_read_pl_data()` or `rapl_write_pl_data()`, primitive fixups, backend `read_raw`/`write_raw`, and unit translation. Removal unregisters zones, restores package power-limit interrupt state, and frees package/domain storage.

## Dependencies
The code depends on CPU hotplug serialization, `linux/powercap.h`, `linux/intel_rapl.h`, x86 MSR feature definitions, perf event infrastructure under `CONFIG_PERF_EVENTS`, sysfs, platform devices, and kernel list/bitmap helpers. It is transport-neutral but assumes the backend register tables are correctly populated.

## Integration Points
Primary integration is the powercap class via `powercap_register_zone()`. MSR and TPMI drivers integrate by providing raw register callbacks and primitive maps. Optional perf integration exposes energy counters as a `power` PMU. CPU hotplug and package topology determine package lifetime for CPU-bound transports.

## Risks
Incorrect primitive masks, unit conversions, or domain maps expose wrong power/energy values. BIOS-locked limits must remain read-only; bypassing `rd->rpl[pl].locked` would violate firmware policy. CPU hotplug races are mitigated with CPU read locks, but backend callers must use the locked variants correctly. The code contains historical spelling in `contraint_to_pl()`, which is harmless but easy to search for incorrectly.

## Test/Build Signals
Build coverage comes from RAPL backend configurations and `MODULE_IMPORT_NS("INTEL_RAPL")` users. Runtime signals include `Found RAPL domain ...`, powercap sysfs zone creation under `intel-rapl`, readable `energy_uj`, constraint files, and optional perf `power` PMU events.
