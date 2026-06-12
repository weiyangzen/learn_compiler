# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_socbb.h

## Purpose
This header defines versioned SoC bounding-box data structures used to describe display, fabric, memory, latency, bandwidth, and voltage/frequency limits for GPU/display configuration.

## Important APIs/Data Structures
`struct gpu_info_voltage_scaling_v1_0` records one voltage/scaling state with clocks such as DSC, DCF, SOC, fabric, display, PHY, DPP, and DRAM speed. `struct gpu_info_soc_bounding_box_v1_0` records latency, bandwidth, DRAM timing, interconnect, urgent return, page size, clock-change, XFC, state count, and up to eight voltage scaling limits.

## Control Flow
There is no executable control flow. These structures are passive ABI/data containers for code that reads GPU info tables and passes bounding-box values to display or power-management calculations.

## Dependencies
The structures use fixed-width `uint32_t` fields and require standard integer typedefs to be available through the including context.

## Integration Points
Display Core, firmware table parsing, or power/display configuration code can use these layouts to consume SoC bounding box values. The `clock_limits[8]` array links global bounding-box values to per-state clock and DRAM-speed limits.

## Risks
The layout is versioned and field-order sensitive. Comments indicate some long DC field names were shortened; consumers must map them correctly. Array size limits the represented voltage states to eight for this version. No endian conversion is encoded in the structure, so readers must know source data endianness.

## Test/Build Signals
Build validation is structural inclusion. Runtime validation is indirect through correct display timing, bandwidth, and latency calculations after parsing GPU info tables into these layouts.
