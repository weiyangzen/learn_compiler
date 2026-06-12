# Research: sources/linux/drivers/gpu/drm/xlnx/zynqmp_disp.h

## Purpose
Declares the public display-controller interface used by ZynqMP DPSUB platform, DP, and KMS code.

## Important APIs/Data Structures
The header defines maximum advertised dimensions, the 44-bit DMA addressing limit, `enum zynqmp_dpsub_layer_id`, and APIs for display enable/disable, clock setup, global alpha, layer format queries, layer programming, layer updates, probe, and remove.

## Control Flow
There is no executable flow. The functions declared here are invoked during platform probe, bridge enable/disable, and DRM atomic plane/CRTC commits.

## Dependencies
The header uses Linux types and forward declarations for DRM format/plane state, platform device, display objects, and subsystem objects. It avoids exposing internal register or DMA structures.

## Integration Points
`zynqmp_kms.c` uses layer APIs for DRM planes. `zynqmp_dpsub.c` calls probe/remove. `zynqmp_dp.c` coordinates display output format and enable sequencing through the display instance in the subsystem.

## Risks
Callers must respect the distinction between live and non-live layer format APIs. The DMA addressing maximum must stay consistent with hardware and `dma_set_mask()` in subsystem probe.

## Test/Build Signals
Compile-time validation catches prototype drift. Runtime validation is through successful display probe and atomic plane updates.
