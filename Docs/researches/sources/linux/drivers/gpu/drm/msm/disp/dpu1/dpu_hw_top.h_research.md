# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_top.h

## Purpose
`dpu_hw_top.h` declares the MDP top-level hardware abstraction and its configuration structures. It is the interface for split-pipe routing, traffic shaping, top clock-force control, danger/safe status, vsync sources, DP PHY mapping, and interface audio selection.

## Important APIs/Data Structures
`struct split_pipe_cfg` describes dual-pipe mode, interface ownership, and split-flush behavior. `struct dpu_danger_safe_status` stores top and per-SSPP danger/safe bits. `struct dpu_vsync_source_cfg` carries pingpong count, frame rate, pingpong IDs, and selected source. `enum dpu_dp_phy_sel` names DP PHY choices. `struct dpu_hw_mdp_ops` is the ops table, and `struct dpu_hw_mdp` wraps a register map plus catalog capabilities.

## Control Flow
No substantial flow exists in this header. Optional callbacks depend on hardware generation and are filled by `dpu_hw_mdptop_init()`.

## Dependencies
It includes DPU catalog, MDSS common types, and utility register-map definitions. It uses `enum dpu_clk_ctrl_type` and catalog clock-control descriptors through those includes.

## Integration Points
KMS holds one `dpu_hw_mdp` and passes it to plane, encoder, debugfs, and topology code. Plane QoS/OT setup can use the MDP top clock-control callback when SSPP-local clock force is unavailable.

## Risks
The `setup_traffic_shaper` callback is declared but not populated in the listed implementation, so users must guard it. Optional version-dependent ops require null checks. Array fields such as `ppnumber[PINGPONG_MAX]` rely on valid `pp_count`.

## Test/Build Signals
Compile signals include successful use by KMS, plane, and top implementation code. Runtime signals include valid ops presence for the active SoC generation and correct debug/status reporting.
