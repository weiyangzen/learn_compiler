# Research: sources/linux/drivers/powercap/intel_rapl_tpmi.c

## Purpose
This file implements the Intel RAPL backend for the TPMI auxiliary bus interface. It discovers RAPL domains from TPMI MMIO domain descriptors, maps TPMI registers into the common RAPL primitive model, and registers per-package RAPL powercap/PMU instances.

## Important APIs/Data Structures
Key structures are `struct tpmi_rapl_package`, `rpi_tpmi[]`, the global `tpmi_rapl_packages` list, and shared `tpmi_control_type`. Primary functions are `parse_one_domain()`, `rapl_check_unit_tpmi()`, `tpmi_rapl_read_raw()`, `tpmi_rapl_write_raw()`, `intel_rapl_tpmi_probe()`, and `intel_rapl_tpmi_remove()`.

## Control Flow
Probe obtains TPMI platform data, allocates a package wrapper, maps the single TPMI resource, and walks it in 128-byte domain records. Each domain header is validated for version, size, mandatory unit/status support, and supported domain type. Valid registers are converted to common RAPL register IDs and power-limit capability bits. The driver then fills `rapl_if_priv`, ensures no package already exists, calls `rapl_add_package()`, and registers a RAPL PMU. Remove reverses PMU, package, and wrapper registration.

## Dependencies
The file depends on `linux/auxiliary_bus.h`, Intel VSEC/TPMI helpers, MMIO `readq()`/`writeq()`, the common RAPL namespace, and the powercap class. It assumes TPMI domain metadata follows the declared version and fixed 128-byte domain size.

## Integration Points
TPMI integrates with RAPL as a package-addressed, non-CPU-hotplug transport by passing `lead_cpu`-less package IDs into common helpers. It shares the `intel-rapl` powercap control type across TPMI package instances and registers/unregisters that control type when the first/last TPMI package appears.

## Risks
Firmware descriptor errors can result in skipped domains or failed probe. System domain exposure is restricted to domain-root packages; missing this check would duplicate platform domains. The raw write path does read-modify-write without extra locking beyond higher-level serialization, so callers depend on RAPL common paths for ordering.

## Test/Build Signals
Build requires TPMI/VSEC and RAPL headers plus `MODULE_IMPORT_NS("INTEL_RAPL")` and `MODULE_IMPORT_NS("INTEL_TPMI")`. Runtime signals include auxiliary device match `intel_vsec.tpmi-rapl`, `intel-rapl` powercap zones, and PMU registration for TPMI packages.
