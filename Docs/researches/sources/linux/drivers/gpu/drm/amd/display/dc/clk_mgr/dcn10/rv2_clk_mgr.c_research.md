# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn10/rv2_clk_mgr.c

## Purpose

This file adapts the Raven 1 clock-manager construction for Raven 2 by replacing the internal DISPCLK/DPREFCLK setters with DCE112 register-based helpers.

## Important APIs/Data Structures

- `rv2_clk_mgr_construct()` is the exported constructor.
- `rv2_clk_internal_funcs` provides `.set_dispclk = dce112_set_dispclk` and `.set_dprefclk = dce112_set_dprefclk`.
- It reuses all base behavior installed by `rv1_clk_mgr_construct()`.

## Control Flow

Construction first calls `rv1_clk_mgr_construct()` to initialize base fields, function callbacks, BIOS-derived clock defaults, and shared Raven update policy. It then overrides `clk_mgr->funcs` with the RV2 internal function table, changing how low-level DISPCLK and DPREFCLK programming is performed while leaving the public update algorithm intact.

## Dependencies

The file depends on `core_types.h`, `clk_mgr_internal.h`, `rv1_clk_mgr.h`, `rv2_clk_mgr.h`, and `dce112/dce112_clk_mgr.h`. It depends on RV1 construction remaining compatible with RV2 state layout.

## Integration Points

Resource construction for RV2 ASICs calls this constructor. The public `clk_mgr_funcs` still come from RV1, but actual clock register writes are routed through DCE112 helpers rather than the RV1 VBIOS SMU DISPCLK helper.

## Risks

Because this is a thin override, any RV2 behavior that diverges from RV1 update sequencing would be missed unless the shared RV1 policy remains valid. Constructor ordering matters: the RV2 function table must be assigned after the RV1 constructor. The file has no separate validation of PP SMU capability differences.

## Test/Build Signals

Build signal is linkage against RV1 and DCE112 clock-manager helpers. Runtime signals include RV2 display modesets using DCE112 DISPCLK/DPREFCLK setters and preserving RV1-style DPP divider sequencing without Raven 1 VBIOS SMU DISPCLK calls.
