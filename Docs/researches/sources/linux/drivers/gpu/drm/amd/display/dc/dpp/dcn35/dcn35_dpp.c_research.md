# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn35/dcn35_dpp.c

## Purpose
This file adapts the DCN3.2 DPP implementation for DCN3.5 by adding DPP clock-control differences, format-converter bias/scale programming, and fine-grain clock-gating control. It constructs via `dpp32_construct` and then swaps in a DCN3.5-specific vtable.

## Important APIs and Data Structures
- `dpp35_dppclk_control` controls `DPP_CLOCK_ENABLE`, optional `DPPCLK_RATE_CONTROL`, and `DISPCLK_R_GATE_DISABLE`.
- `dpp35_program_bias_and_scale_fcnv` writes FCNV bias and scale registers from `struct dc_bias_and_scale` or restores defaults when invalid.
- `dpp35_construct` creates the base DCN3 DPP through `dpp32_construct`, overrides `base.funcs`, and sets a cursor-memory workaround flag for selected ASIC revisions.
- `dpp35_set_fgcg` toggles `DPP_FGCG_REP_DIS`.
- `dcn35_dpp_funcs` mostly mirrors DCN3.2 while enabling FCNV bias/scale and the DCN3.5 clock control.

## Control Flow
- Construction performs a DCN3.2 initialization, then replaces the vtable with `dcn35_dpp_funcs`. For hardware internal revisions below `0x40`, it sets `dispclk_r_gate_disable` to work around cursor memory stuck in light sleep.
- Clock control branches on enable/disable, whether a rate-control mask exists, and whether the workaround flag is active.
- Bias/scale programming writes either zero/default scale values or caller-provided per-channel values.

## Dependencies
- Includes `core_types.h`, `dcn35/dcn35_dpp.h`, and `reg_helper.h`.
- Relies on DCN3.2 construction and DCN3/DCN2 helper functions through included headers and vtable assignments.
- Uses DC context ASIC revision data and register masks in `struct dcn35_dpp_shift`/`mask`.

## Integration Points
- Resource construction for DCN3.5 calls `dpp35_construct`.
- Plane setup can invoke `dpp_program_bias_and_scale` for FCNV adjustments.
- Clock management uses the `dpp_dppclk_control` vtable hook when enabling or disabling DPP clocking.

## Risks
- Clock gating workaround is revision-sensitive; applying it too broadly can affect power, while missing it can leave cursor memory inaccessible.
- Default FCNV scale constant `0x1F000` is hardware-format-specific and should not be changed without register spec validation.
- The vtable intentionally keeps BLNDGAM/SHAPER/3DLUT null like DCN3.2; callers must not assume DCN3.0 color block availability.

## Test and Build Signals
- Build validates the DCN3.5 shift/mask casts and vtable shape.
- Runtime validation should cover DPP enable/disable, cursor visibility on affected ASIC revisions, FCNV bias/scale enabled and disabled, and FGCg toggling.
- Power-management tests should observe `DPP_CLOCK_ENABLE`, `DISPCLK_R_GATE_DISABLE`, and `DPP_FGCG_REP_DIS` transitions.
