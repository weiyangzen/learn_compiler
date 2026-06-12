# Research: sources/linux/drivers/gpu/drm/xlnx/zynqmp_dpsub.h

## Purpose
Defines the shared subsystem object and topology enums for the ZynqMP DisplayPort Subsystem driver.

## Important APIs/Data Structures
`enum zynqmp_dpsub_port` identifies live inputs and output ports. `enum zynqmp_dpsub_format` identifies display output formats. `struct zynqmp_dpsub` stores device, clocks, topology bitmask, DMA/live mode, DRM bridge/display/DP/layer pointers, DMA alignment, and optional audio state.

## Control Flow
There is no executable flow except audio stub inlines when audio is disabled. The platform driver fills the structure during probe and all submodules read/update it.

## Dependencies
The header depends on Linux types and forward declarations for clocks, DRM bridge, display, DP, DRM/KMS, and audio objects.

## Integration Points
Every Xilinx DPSUB source includes or relies on this contract. It is the shared state container connecting platform, display, DP, KMS, and audio code.

## Risks
State ownership is split: some allocations are devm-managed, while `zynqmp_dpsub_release()` frees subsystem/display allocations when DRM-managed release has not taken over. Incorrect lifetime handling would affect all submodules.

## Test/Build Signals
Compile-time validation checks enum/struct field consistency. Runtime validation is successful probe and cleanup across DMA-enabled and non-DRM paths.
