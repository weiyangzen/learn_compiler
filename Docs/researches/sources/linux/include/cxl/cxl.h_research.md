# Research: sources/linux/include/cxl/cxl.h

## Purpose
This header defines common CXL core device state, register mapping structures, DPA partition descriptors, and a typed devm allocation helper for CXL devices.

## Important APIs and Data Structures
`enum cxl_devtype` distinguishes vendor type-2 memory-like devices from class memory devices. `struct cxl_regs` groups mapped component, device, PMU, RCH, and RCD register blocks. `struct cxl_register_map` describes discovered register block resources. `struct cxl_dpa_perf` and `struct cxl_dpa_partition` describe device physical address ranges and QoS data. `struct cxl_dev_state` is the central state object with device pointers, register maps, mailbox, DPA resources, serial, media state, and optional features state.

## Control Flow
CXL drivers discover DVSEC/register-location data, populate register maps, allocate a `cxl_dev_state` through `_devm_cxl_dev_state_create()` or `devm_cxl_dev_state_create()`, initialize mailbox/register state, then use the state throughout probe and runtime management.

## Dependencies
The header depends on NUMA node/access-coordinate definitions, I/O resources, and the CXL mailbox header.

## Integration Points
CXL memory, type-2, mailbox, feature, PMU, RAS, and region-management code share this state. The macro enforces that driver-specific state embeds `struct cxl_dev_state` as the first member for safe casting.

## Risks
Incorrect register-map offsets or sizes can lead to invalid MMIO. The allocation macro assumes the embedded member is first; violating that is caught by static assertions. DPA partition counts must not exceed `CXL_NR_PARTITIONS_MAX`.

## Test and Build Signals
Signals include CXL driver builds, probe on classmem and devmem devices, register discovery tests, mailbox initialization, DPA resource setup, and static assertion coverage for embedded state layout.
