# Research: sources/linux/drivers/media/platform/mediatek/mdp3/mtk-mdp3-core.c

## Purpose
Implements the MDP3 platform driver core. It probes compatible MDP3 RDMA/WROT nodes, discovers MMSYS/mutex/SCP infrastructure, allocates workqueues and command queue clients, registers the V4L2 mem2mem device, and handles suspend/resume coordination.

## Important APIs/Data Structures
Key entry points are `mdp_vpu_get_locked`, `mdp_vpu_put_locked`, `mdp_video_device_release`, `mdp_probe`, `mdp_remove`, `mdp_suspend`, and `mdp_resume`. Internal helpers include `__get_pdev_by_id`, `mdp_put_device`, and `mdp_mm_subsys_deploy`. The module registers `mdp_driver` with OF matches for MT8183, MT8188, and MT8195 MDP3 nodes.

## Control Flow
Probe allocates `struct mdp_dev`, verifies the resource address is the controlling MDP node, deploys MMSYS and mutex devices, acquires mutexes for configured pipelines, configures components, creates job and clock workqueues, acquires SCP/remoteproc handles, creates CMDQ clients, registers a V4L2 device, and delegates video node creation to `mdp_m2m_device_register`. VPU use is reference-counted: the first streaming context boots remoteproc, registers IPI handlers, and initializes shared firmware memory; the last context deinitializes and unregisters IPI handlers.

## Dependencies
Uses Linux platform, OF, PM runtime, remoteproc, MediaTek SCP, CMDQ mailbox, V4L2, vb2 DMA-contig, MMSYS, mutex, and MDP3 component/mem2mem/VPU headers. Platform data from the OF match drives compatible strings, component data, pipeline mutex IDs, and format limits.

## Integration Points
This is the owning object for `struct mdp_dev`; all MDP3 mem2mem contexts, CMDQ jobs, component arrays, VPU state, and V4L2 devices hang off it. It integrates with `mtk-mdp3-m2m.c` for user-facing operation, `mtk-mdp3-vpu.c` for firmware planning, and component/CMDQ code for hardware execution.

## Risks
Probe has many staged resources, so error unwind order matters. A non-control component node intentionally exits after storing driver data, which can be confused with partial registration. VPU reference counting assumes callers hold the MDP lock. Suspend waits for `job_count` and can return `-EBUSY` if CMDQ callbacks do not drain.

## Test/Build Signals
Build signals are successful module compilation and OF match table emission. Runtime signals include `/dev/video*` registration from the mem2mem layer, successful SCP and CMDQ client creation, no probe-defer loops for infra devices, and suspend logs showing jobs drained before sleep.
