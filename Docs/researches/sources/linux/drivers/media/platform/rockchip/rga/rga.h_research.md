# Research: sources/linux/drivers/media/platform/rockchip/rga/rga.h

## Purpose
`rga.h` is the shared private header for the Rockchip RGA driver. It defines format, frame, context, device, buffer, address-offset structures, MMIO helpers, and cross-file function declarations.

## Important APIs/Data Structures
`struct rga_fmt` maps V4L2 FourCCs to depth, UV factor, subsampling divisors, color swap, and hardware format. `struct rga_frame` stores dimensions, color space, crop/compose rectangle, format pointer, pixel format, stride, and size. `struct rga_ctx` is the per-file mem2mem context with input/output frames, control handler, sequence counters, and transform controls. `struct rockchip_rga` stores device-wide V4L2/mem2mem/video state, MMIO, clocks, version, locks, current context, and command buffer. `struct rga_vb_buffer` extends vb2 with RGA MMU descriptors and plane offsets. Inline helpers provide file/context conversion, vb2 conversion, and MMIO read/write/modify.

## Control Flow
The header itself has no main flow. Its structures are populated by `rga.c`, buffer descriptors are prepared by `rga-buf.c`, and hardware command fields are consumed by `rga-hw.c`.

## Dependencies
It depends on platform device declarations, V4L2 controls/device/file-handle types, and vb2 V4L2 buffer types. MMIO helpers assume `rga->regs` is already mapped.

## Integration Points
All RGA implementation files include this header. `rga_get_frame()`, `rga_qops`, and `rga_hw_start()` form the main cross-file interface.

## Risks
Shared structure changes affect userspace ioctls, queue setup, command generation, and interrupt completion simultaneously. The MMIO helpers do no locking; callers must use the driver mutex/spinlock/runtime PM discipline.

## Test/Build Signals
Compile all three RGA objects together to catch structure and prototype drift. Runtime signals include correct per-file context isolation, format-dependent stride/offset calculations, and stable MMIO access under runtime PM.
