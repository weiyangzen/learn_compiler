# Research: sources/linux/drivers/gpu/drm/xlnx/zynqmp_dpsub.c

## Purpose
Implements the ZynqMP DisplayPort Subsystem platform driver. It owns device allocation, clock discovery, device-tree topology parsing, resource probe ordering, runtime PM, shutdown, and module registration.

## Important APIs/Data Structures
The central object is `struct zynqmp_dpsub` from the header. Local functions initialize APB/video/audio clocks, parse connected graph ports, release the subsystem, and implement platform probe/remove/shutdown.

## Control Flow
Probe allocates `dpsub`, sets DMA masks and reserved memory, initializes clocks, parses DT ports, enables runtime PM, probes DP first, probes display second, adds the bridge, initializes DRM when DMA-backed output is enabled, and then initializes audio. Remove unwinds audio, DRM, bridge, display, DP, PM, clocks, reserved memory, and final allocation.

## Dependencies
The driver depends on platform device APIs, OF graph parsing, clocks, runtime PM, reserved memory, DRM module platform registration, and internal DP/display/KMS/audio modules.

## Integration Points
This file sequences all Xilinx DPSUB submodules. It supplies shared subsystem state, bridge pointer, layer pointers, DMA alignment, clock source flags, and connected port topology.

## Risks
DT topology is constrained: only one live input, DP output required, live input requires PL video clock, and PL output/live audio paths are ignored or unsupported. Probe error cleanup differs when DRM has taken over release responsibility.

## Test/Build Signals
Build requires platform/OF/DRM infrastructure. Runtime probe logs, DT validation errors, clock failures, bridge registration, and DRM device registration are the main signals.
