# Research: sources/linux/drivers/media/platform/mediatek/mdp3/mtk-mdp3-core.h

## Purpose
Declares the shared MDP3 core data model. It centralizes platform configuration, multimedia subsystem references, global device state, pipeline metadata, VPU ownership helpers, and video-device release hooks.

## Important APIs/Data Structures
Important types include `enum mdp_infra_id`, `enum mdp_mm_subsys_id`, `enum mdp_buffer_usage`, `struct mdp_platform_config`, `enum mdp_pipe_id`, `struct mtk_mdp_driver_data`, `struct mdp_mm_subsys`, `struct mdp_dev`, and `struct mdp_pipe_info`. Exported functions are `mdp_vpu_get_locked`, `mdp_vpu_put_locked`, `mdp_vpu_register`, `mdp_vpu_unregister`, and `mdp_video_device_release`.

## Control Flow
The header establishes how probe-time platform data drives runtime control. `mdp_dev` owns the workqueues, VPU, SCP, CMDQ clients, waitqueue, V4L2 objects, locks, suspend flag, and job counter that the mem2mem and CMDQ paths coordinate around.

## Dependencies
Includes V4L2 device and mem2mem headers, MediaTek MMSYS and mutex headers, and MDP3 component and VPU headers. It references format and limit types supplied by the regs header through platform data consumers.

## Integration Points
`mtk-mdp3-core.c` allocates and fills `struct mdp_dev`; `mtk-mdp3-m2m.c` stores a pointer to it per open context; `mtk-mdp3-vpu.c` uses `container_of` from `mdp_vpu_dev`; component and CMDQ paths read platform configuration and command clients from it.

## Risks
The sequential infra enum is called out as order-sensitive because deployment assumes paired MMSYS/MUTEX IDs. `MDP_PP_MAX` bounds parallel CMDQ clients and shared config memory; platform data with a larger `pp_used` would overrun arrays. Locks are documented by comments and must be honored by users.

## Test/Build Signals
The header is exercised by all MDP3 objects at build time. Useful runtime signals are consistent platform data selection, valid mutex acquisition for every `mdp_pipe_info`, and correct cleanup through `mdp_video_device_release`.
