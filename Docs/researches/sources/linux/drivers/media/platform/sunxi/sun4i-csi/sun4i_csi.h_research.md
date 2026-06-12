# Research: sources/linux/drivers/media/platform/sunxi/sun4i-csi/sun4i_csi.h

## Purpose
This header defines the shared sun4i CSI register map, format metadata, pad indexes, and central device state used by the three implementation files.

## Important APIs/Data Structures
Important definitions include `CSI_*` register offsets and bit helpers, `CSI_MAX_BUFFER`, `CSI_MAX_WIDTH`, `CSI_MAX_HEIGHT`, enums for input/output formats and YUV ordering, `struct sun4i_csi_format`, and `struct sun4i_csi`. Exported symbols include subdev ops, internal ops, `sun4i_csi_find_format`, `sun4i_csi_dma_register/unregister`, and `sun4i_csi_v4l2_register`.

## Control Flow
The header has no runtime control flow, but it defines how control flows across files: core probe calls DMA and V4L2 registration, DMA calls format lookup at stream start, and V4L2 exposes the local subdev ops.

## Dependencies
It includes media controller, V4L2 async/device/fwnode, and videobuf2 headers. Its structs embed media pads, video devices, V4L2 subdevs, vb2 queues, spinlocks, mutexes, DMA scratch buffer state, and remote-subdev references.

## Integration Points
The register macros are consumed by both DMA streaming and runtime PM code. The `struct sun4i_csi` instance is the shared integration object between platform resources, media graph state, V4L2 format state, async binding, and vb2 buffer scheduling.

## Risks
Constants such as two hardware buffer slots and 8192-pixel maximum dimensions shape userspace behavior. Any register macro error propagates directly to hardware programming. Shared mutable fields such as `fmt`, `current_buf`, and `src_subdev` require the locking discipline implemented in the C files.

## Test/Build Signals
Compilation of all sun4i CSI objects is the main header validation. Type mismatches or missing prototypes surface as build failures, while register mistakes only show up through runtime capture behavior.
