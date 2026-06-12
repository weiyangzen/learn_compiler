# Research: sources/linux/drivers/media/platform/mediatek/mdp/mtk_mdp_core.h

## Purpose
Defines the shared legacy MDP driver state used by core, mem2mem, VPU, component, and register-marshalling files.

## Important APIs/Data Structures
Key types are `struct mtk_mdp_fmt`, `struct mtk_mdp_frame`, `struct mtk_mdp_variant`, `struct mtk_mdp_dev`, and `struct mtk_mdp_ctx`. It also defines format flags, context-state bits, debug macros via external level, and control/frame/address containers.

## Control Flow
No executable flow exists. The structures describe lifecycle ownership: one `mtk_mdp_dev` owns component/context lists, V4L2 device, workqueues, VPU device, and mem2mem device; each `mtk_mdp_ctx` owns source/destination frames, controls, VPU instance, file handle, and job work.

## Dependencies
Depends on V4L2 controls/devices/mem2mem, videobuf2 DMA-contig, the VPU wrapper, and component declarations.

## Integration Points
All legacy MDP files include this header, making it the central internal ABI between queue handling, hardware parameter packing, and platform lifecycle code.

## Risks
State bits protected by `slock` must be accessed through helper paths. Format depth/row-depth assumptions feed payload sizing and VPU plane sizes; inconsistent changes can cause DMA underruns or buffer-size mismatches.

## Test/Build Signals
Compile failures expose incompatible struct changes. Runtime signals include correct default formats, crop/compose negotiation, and VPU process structures matching queued buffers.
