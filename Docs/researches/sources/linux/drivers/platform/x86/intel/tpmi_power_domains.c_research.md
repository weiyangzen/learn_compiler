# Research: sources/linux/drivers/platform/x86/intel/tpmi_power_domains.c

## Purpose
Builds CPU-to-TPMI power-domain mapping for Intel platforms and exports helpers used by TPMI-based drivers such as SST.

## Important APIs/Data Structures
Per-CPU `struct tpmi_cpu_info` stores package id, die id, module id, local punit core id, and power-domain id derived from `MSR_PM_LOGICAL_ID`. A hash table maps package/domain/core tuples to Linux CPU numbers. `tpmi_power_domain_mask` and `domain_die_map` track CPUs and die ids per domain.

## Control Flow
Module init matches supported CPUs, allocates per-domain masks/maps, initializes a CPU hotplug state, and populates info for online CPUs. The hotplug callback reads logical id MSR fields, records valid domain data, updates masks/maps, and inserts hash entries. Exported lookup helpers translate between Linux CPU, punit core id, power-domain id, and Linux die id.

## Dependencies
Uses x86 CPU matching, MSR reads, CPU hotplug callbacks, per-CPU storage, cpumasks, hash tables, mutexes, and module exports.

## Integration Points
`isst_tpmi_core.c` imports the `INTEL_TPMI_POWER_DOMAIN` namespace and uses these helpers to map TPMI power-domain/register instances to Linux CPUs and dies.

## Risks
Mappings depend on MSR layout and supported CPU model matching. Invalid domain ids return errors, so TPMI consumers must handle topology gaps. Domain mask allocation assumes the fixed `MAX_POWER_DOMAINS` limit.

## Test/Build Signals
Runtime signals include successful hotplug state setup, valid `tpmi_get_*` lookups for online CPUs, and correct cleanup on module exit. Build failures occur if exported helper prototypes drift from the header.
