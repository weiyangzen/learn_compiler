# Research: sources/linux/drivers/gpu/drm/xlnx/zynqmp_disp.c

## Purpose
Implements the ZynqMP DisplayPort Subsystem display controller side: AV buffer programming, blender setup, display layer format handling, DPDMA channel use, pixel clock setup, and display probe/remove.

## Important APIs/Data Structures
Core internal structures are `struct zynqmp_disp`, `struct zynqmp_disp_layer`, `struct zynqmp_disp_layer_dma`, and `struct zynqmp_disp_format`. Public APIs include display enable/disable, clock setup, global alpha, layer format enumeration, layer enable/disable, layer format programming, layer framebuffer update, probe, and remove.

## Control Flow
Probe maps `blend` and `av_buf` resources, creates layers, requests DPDMA channels when DMA mode is enabled, and records DMA alignment. Plane updates set layer formats, prepare repeated interleaved DMA descriptors per framebuffer plane, and enable AV buffer plus blender paths. Display enable programs RGB output, black background, clock source selection, AV buffer channels, and audio path; disable reverses AV buffer/audio/channel state.

## Dependencies
The implementation depends on DRM format info and framebuffer DMA helpers, DMA engine interleaved transfers, Xilinx DPDMA peripheral configuration, Linux clocks through the subsystem, MMIO register definitions from `zynqmp_disp_regs.h`, and subsystem state from `zynqmp_dpsub.h`.

## Integration Points
`zynqmp_kms.c` calls layer format/update/enable/disable and global alpha helpers during atomic plane commits. `zynqmp_dp.c` relies on display enable/disable and output format coordination. `zynqmp_dpsub.c` owns probe/remove sequencing.

## Risks
Layer state assumes the plane has been disabled before incompatible format changes. DMA descriptor preparation can fail and blocks plane update. Live layer handling bypasses memory DMA, so mode selection must match the parsed device-tree live/DMA topology.

## Test/Build Signals
Build requires DRM, DMA engine, Xilinx DPDMA, and register definitions. Runtime signals include successful resource mapping, DMA channel request, clock-rate messages, layer update failures, and visible output after atomic commits.
