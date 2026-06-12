# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_top.c

## Purpose
`dpu_hw_top.c` implements the MDP top-level hardware wrapper. It controls split-display routing, top-level clock force bits, danger/safe status readback, watchdog/vsync source setup, audio interface selection, and DP PHY-to-interface mapping.

## Important APIs/Data Structures
The exported constructor is `dpu_hw_mdptop_init()`. `_setup_mdp_ops()` fills `struct dpu_hw_mdp_ops` with callbacks based on MDSS major version. The file consumes `struct split_pipe_cfg`, `struct dpu_danger_safe_status`, `struct dpu_vsync_source_cfg`, and `enum dpu_dp_phy_sel`.

## Control Flow
Initialization validates MMIO, allocates `struct dpu_hw_mdp`, assigns register base and catalog caps, then installs version-appropriate ops. Split-pipe setup computes lower/upper pipe control based on enabled state, command/video mode, controlling interface, and split flush. Vsync setup writes per-pingpong source fields on older hardware and delegates watchdog timer programming. DP PHY selection builds a packed mapping with `FIELD_PREP()`.

## Dependencies
The file depends on Linux bitfield helpers, DRM managed allocation, DPU HWIO register offsets, catalog clock-control metadata, shared MDSS enums, and `dpu_hw_clk_force_ctrl()` from util code.

## Integration Points
KMS initializes the top wrapper as `dpu_kms->hw_mdp`. Plane code may fall back to MDP top clock-force control for SSPPs. Encoders/CRTCs use split-pipe and vsync source ops during topology setup. Debugfs uses danger/safe status ops.

## Risks
Danger/safe bit decoding is hard-coded to legacy SSPP bit positions. Vsync source programming uses a fixed `pp_offset` table with limited pingpong coverage. Version gating must match hardware: v5+ DP PHY selection and v4/v5 audio select are conditional.

## Test/Build Signals
Build signals include matching register offset macros and catalog clock-control arrays. Runtime signals include correct dual-pipe display, watchdog-backed vsync, debugfs danger/safe readout, DP output on SC8180X-style mappings, and no bad clock-force writes.
