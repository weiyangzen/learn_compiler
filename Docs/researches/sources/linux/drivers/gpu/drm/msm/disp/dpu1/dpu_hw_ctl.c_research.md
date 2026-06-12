# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_ctl.c

## Purpose
`dpu_hw_ctl.c` implements CTL path register programming. CTL coordinates layer blending, active pipeline topology, module flush masks, start/prepare triggers, reset handling, and per-generation topology registers for interfaces, writeback, CWB, merge-3D, DSC, DSPP, CDM, and peripheral flush.

## Important APIs/Data Structures
The exported API is `dpu_hw_ctl_init()`, which fills `struct dpu_hw_ctl_ops`. Internal state is in `struct dpu_hw_ctl`, especially pending flush masks. Important functions include `dpu_hw_ctl_trigger_flush_v1()`, `dpu_hw_ctl_update_pending_flush_*()`, `dpu_hw_ctl_reset_control()`, `dpu_hw_ctl_wait_reset_status()`, `dpu_hw_ctl_clear_all_blendstages()`, `dpu_hw_ctl_setup_blendstage()`, `dpu_hw_ctl_intf_cfg_v1()`, and `dpu_hw_ctl_reset_intf_cfg_v1()`.

## Control Flow
Callers OR module-specific bits into cached pending masks through update ops. `trigger_flush()` writes either the legacy single CTL_FLUSH value or, on DPU 5+, per-module flush registers followed by CTL_FLUSH. Interface setup writes CTL_TOP/active registers based on generation. Reset writes `CTL_SW_RESET` and polls for completion. Blendstage setup converts stage/pipe config into CTL_LAYER register fields.

## Dependencies
The file depends on DPU register I/O, catalog mixer/CTL data, SSPP enums, DPU tracepoints, DRM managed allocation, Linux delay/polling helpers, and MDSS version information.

## Integration Points
All encoder paths update CTL flushes and setup topology through this wrapper. Plane/mixer composition uses blendstage and active-pipe ops. Writeback cleanup calls `reset_intf_cfg()` on newer hardware. Interrupt-driven waits inspect `get_flush_register()` and `is_started()`.

## Risks
Flush-bit mappings are generation-specific and fragile; wrong bits can prevent hardware updates or flush unrelated blocks. `test_bit(DPU_MIXER_SOURCESPLIT, &ctx->mixer_hw_caps->features)` uses the first mixer caps when deciding source split, so mixed capabilities would be risky. Reset polling has a fixed timeout. DPU 12+ changes active pipe/LM programming and omits older blendstage ops.

## Test/Build Signals
Build validates ops and enum mappings. Runtime signals include CTL flush register clearing, successful modesets and atomic commits, no reset timeout errors, correct z-order/stage composition, and working writeback/interface teardown on DPU 5+.
