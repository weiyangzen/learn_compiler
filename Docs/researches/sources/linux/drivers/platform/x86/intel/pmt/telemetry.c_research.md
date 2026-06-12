# Research: sources/linux/drivers/platform/x86/intel/pmt/telemetry.c

## Purpose
Implements Intel PMT telemetry endpoint registration, lifetime management, feature grouping, and read helpers for telemetry and crashlog MMIO regions exposed by VSEC auxiliary devices.

## Important APIs/Data Structures
`struct pmt_telem_priv` owns decoded `intel_pmt_entry` instances. `struct telem_endpoint` instances are allocated per entry and protected by krefs. `telem_array` is an xarray mapping PMT device ids to entries. Exported APIs include `pmt_telem_get_next_endpoint()`, `pmt_telem_register_endpoint()`, `pmt_telem_get_endpoint_info()`, `pmt_telem_read()`, `pmt_telem_read32()`, `pmt_telem_find_and_register_endpoint()`, `intel_pmt_get_regions_by_feature()`, and `intel_pmt_put_feature_group()`.

## Control Flow
Probe allocates room for all VSEC resources, calls `intel_pmt_dev_create()` under `ep_lock`, skips reserved entries, counts successful entries, and asks discovery to attach feature flags. Header decode pulls access type, GUID, base offset, and size from discovery MMIO while filtering early fixed-block overlaps. Removal marks/destroys PMT devices and drops endpoint references. Read helpers translate sample ids into byte offsets and copy qword or dword telemetry data.

## Dependencies
Uses auxiliary bus, Intel VSEC/PMT helpers, xarray, mutexes, krefs, MMIO accessors, PCI mapping helpers, and PMT feature metadata.

## Integration Points
Matches `intel_vsec.telemetry`. Client drivers register endpoints by id or by device/GUID/position and must unregister when finished. `intel_pmt_get_regions_by_feature()` exposes regions with VSEC mapping metadata for feature-oriented consumers.

## Risks
Endpoint lifetime is split between device removal and external clients; callers must handle `-ENODEV` and `-EPIPE`. Bounds checks depend on decoded region size. Feature grouping fails if VSEC mapping lookup fails for any matching region.

## Test/Build Signals
Build requires `INTEL_PMT` and `INTEL_VSEC` namespace imports. Runtime signals include PMT telemetry device creation, visible endpoint ids, successful client reads, and errors for absent ids, out-of-bounds reads, or device removal during reads.
