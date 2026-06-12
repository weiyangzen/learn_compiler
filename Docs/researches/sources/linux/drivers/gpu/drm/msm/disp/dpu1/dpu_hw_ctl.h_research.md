# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_ctl.h

## Purpose
`dpu_hw_ctl.h` declares the CTL hardware abstraction. CTL is the DPU control path that starts software-controlled transfers, tracks pending flushes, configures output topology, resets paths, and programs mixer blend stages or active pipeline bitmaps.

## Important APIs/Data Structures
`enum dpu_ctl_mode_sel` distinguishes video and command interface modes. `struct dpu_hw_stage_cfg` maps blend stages to SSPP pipes and multirect indices. `struct dpu_hw_intf_cfg` describes output topology, including INTF, WB, merge-3D, CDM, DSC, CWB, stream selection, and master interface. `struct dpu_hw_ctl_ops` exposes start/prepare/flush/reset/topology/blend/active-pipe operations. `struct dpu_hw_ctl` stores catalog caps, mixer caps, MDSS version, and pending flush masks.

## Control Flow
The header itself only declares the control contract. Callers initialize a CTL object through `dpu_hw_ctl_init()` and then use ops to cache pending flushes, trigger hardware flush/start, configure active topology, and reset/clear state.

## Dependencies
The header depends on DPU MDSS, utility, catalog, and SSPP definitions. It references numerous DPU enum domains: interfaces, writeback, merge-3D, CDM, DSC, DSPP, layer mixers, and source pipes.

## Integration Points
Physical encoders use CTL ops to set interface/writeback topology and flush output blocks. Plane/mixer code uses blendstage and active-pipe operations. Interrupt waits use CTL start and flush state. CDM/CWB/DSC wrappers rely on CTL flush APIs to latch their programming.

## Risks
The ops table has optional members that vary by hardware version; callers must check for function presence when using generation-specific features. The topology config is broad and low-level, so stale fields in a reused `dpu_hw_intf_cfg` could activate unintended blocks if not zero-initialized.

## Test/Build Signals
Compilation catches struct and function pointer mismatches. Runtime signals include successful CTL initialization, correct flush and start behavior, valid active topology in register dumps, and no NULL-op dereferences on older hardware.
