# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_kms.c

## Purpose
`dpu_kms.c` is the main DPU KMS platform driver and DRM modeset integration file. It probes the device, maps MMIO, initializes clocks/PM/interconnects/MMU/RM/hardware wrappers, creates DRM planes/CRTCs/encoders/connectors/writeback, wires commit/vblank/IRQ callbacks, supports debugfs, and registers the platform driver.

## Important APIs/Data Structures
Important entry points include `dpu_dev_probe()`, `dpu_kms_init()`, `dpu_kms_hw_init()`, `dpu_kms_destroy()`, `msm_dpu_register()`, and `msm_dpu_unregister()`. The `kms_funcs` table implements `struct msm_kms_funcs`. Global atomic resource state is managed by `dpu_kms_get_existing_global_state()`, `dpu_kms_get_global_state()`, and private object state funcs. Display setup helpers initialize DSI, DP, HDMI, and writeback encoders.

## Control Flow
Probe allocates `struct dpu_kms`, configures OPP/clocks/IRQ/MMIO/interconnect paths, then enters `msm_drv_probe()`. KMS init sets OPP rate, initializes `msm_kms`, enables runtime PM, and stores the DRM device. Hardware init resumes PM, reads core revision, obtains catalog/UBWC data, initializes MMU, RM, MDP top, VBIF, performance, interrupts, mode limits, DRM objects, and VBIF memtypes. Commit callbacks resume PM, kickoff active CRTCs, wait for encoder completion, and complete commits.

## Dependencies
This file depends on DRM core, vblank, writeback, framebuffer helpers, MSM DRM/KMS/MMU/GEM helpers, DPU resource manager, encoders, CRTCs, planes, VBIF, writeback, interrupts, performance, tracepoints, OF match catalog data, runtime PM, clocks, OPP, and interconnect APIs.

## Integration Points
It is the integration root for the listed hardware wrappers: it initializes MDP top and VBIF directly, initializes RM which owns SSPP/LM/pingpong/writeback/etc., and creates planes using `dpu_plane_init*()`. Debugfs connects hardware register dumps and log masks to DRM debugfs.

## Risks
Error paths must unwind PM/MMU/global state safely; mistakes can leave runtime PM or GPUVM state active. Plane count is capped by `MAX_PLANES`. Writeback initialization hard-codes `WB_2`. OF match data controls the catalog, so incorrect compatible data breaks nearly all downstream hardware programming.

## Test/Build Signals
Build signals include successful platform-driver registration and all referenced catalog symbols. Runtime signals include probe success, DRM device creation, functional DSI/DP/HDMI/writeback modeset, working vblank/commit flow, runtime suspend/resume, debugfs register dumps, and usable crash snapshots.
