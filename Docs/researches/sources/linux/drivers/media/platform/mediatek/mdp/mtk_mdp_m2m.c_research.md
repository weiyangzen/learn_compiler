# Research: sources/linux/drivers/media/platform/mediatek/mdp/mtk_mdp_m2m.c

## Purpose
Implements the legacy MDP V4L2 mem2mem frontend: formats, queue operations, controls, crop/compose negotiation, context lifecycle, worker scheduling, and video-device registration.

## Important APIs/Data Structures
Defines the supported format table, default hardware variant limits, V4L2 ioctl ops, vb2 queue ops, file operations, and m2m device ops. Public functions are `mtk_mdp_ctx_state_lock_set`, `mtk_mdp_register_m2m_device`, and `mtk_mdp_unregister_m2m_device`.

## Control Flow
Open allocates a context, creates controls, initializes m2m queues, loads/registers VPU firmware for the first context, sets default formats, and adds the context list entry. Streaming initializes the VPU once per context. Device-run queues work; the worker prepares DMA addresses, fills VPU source/destination/misc fields through `mtk_mdp_regs.c`, calls `mtk_mdp_vpu_process`, and completes buffers. Selection and format ioctls clamp sizes, alignments, and scaling ratios.

## Dependencies
Depends on V4L2 mem2mem, videobuf2 DMA-contig, runtime PM, VPU firmware APIs, and register/VPU marshalling helpers.

## Integration Points
Registered by `mtk_mdp_core.c`. Uses `mtk_mdp_hw_set_*` to populate `ctx->vpu.vsi` and `mtk_mdp_vpu_*` for firmware commands.

## Risks
Scaler ratio checks use integer division, so edge cases around small sizes need care. Stop streaming drains buffers as errors. First-context VPU registration and shared `ctx_num` are protected by the device lock and must remain balanced on open failure/release.

## Test/Build Signals
Signals include `/dev/video2` registration, `VIDIOC_ENUM_FMT`, queue setup sizes, VPU init on streamon, successful m2m buffer completion, and error completion after watchdog-set `MTK_MDP_CTX_ERROR`.
