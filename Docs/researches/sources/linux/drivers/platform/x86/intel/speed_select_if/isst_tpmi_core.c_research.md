# Research: sources/linux/drivers/platform/x86/intel/speed_select_if/isst_tpmi_core.c

## Purpose
Implements the TPMI-backed Intel Speed Select Technology core, including TPMI SST instance enumeration, power-domain mapping, ioctl handling, performance profile parsing, CLOS/core-power controls, suspend/resume state preservation, and `/dev/isst_tpmi`.

## Important APIs/Data Structures
Important state includes `struct tpmi_sst_struct` for each auxiliary device, `struct tpmi_per_power_domain_info` for package/domain instances, `struct tpmi_sst_common_struct` for global misc-device state, `struct perf_level` for decoded SST-PP levels, and static `isst_common`. Exported APIs are `tpmi_sst_init()`, `tpmi_sst_exit()`, `tpmi_sst_dev_add()`, `tpmi_sst_dev_remove()`, `tpmi_sst_dev_suspend()`, and `tpmi_sst_dev_resume()`.

## Control Flow
Device add maps TPMI resources, discovers instances and power domains, maps cdie/domain ids to Linux topology, parses performance profile data, enables runtime PM, and links instances into global lists. The misc ioctl handler dispatches TPMI-specific SST commands for core-power state, CLOS parameters and associations, performance level get/set, feature enablement, base/turbo frequency data, masks, and instance counts. Suspend records feature state and disables dynamic SST features when needed; resume restores saved controls.

## Dependencies
Uses Intel TPMI resource APIs, TPMI power-domain mapping helpers, auxiliary devices, misc char devices, runtime PM, mutexes, CPU/package topology helpers, bitfield extraction, user-copy ioctls, and UAPI SST TPMI command definitions.

## Integration Points
Called by `isst_tpmi.c` for auxiliary lifecycle. Imports `INTEL_TPMI` and `INTEL_TPMI_POWER_DOMAIN`. User-space SST tooling accesses `/dev/isst_tpmi`, while topology mapping comes from `tpmi_power_domains.c`.

## Risks
This file contains many hardware bit offsets; register layout drift can silently corrupt decoded limits. Domain/partition mapping is complex and platform-specific. Dynamic feature disabling on suspend has user-visible policy effects. Ioctl copy and bounds checks are critical because commands expose power and performance controls.

## Test/Build Signals
Build requires TPMI and power-domain namespaces plus SST UAPI structures. Runtime signals include `/dev/isst_tpmi`, successful instance count ioctl, correct profile data across packages/domains, and restored CLOS/SST-PP state across suspend/resume.
