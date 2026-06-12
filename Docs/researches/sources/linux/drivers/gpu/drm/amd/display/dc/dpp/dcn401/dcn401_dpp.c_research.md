# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn401/dcn401_dpp.c

## Purpose
This file implements the top-level DCN4.01 DPP adapter: construction, basic DPP setup, state read skeleton, vtable definition, and line-buffer partition calculations. It reuses much of DCN3 color/converter behavior while switching scaler and cursor hooks to DCN4.01-specific implementations.

## Important APIs and Data Structures
- Public functions are `dpp401_read_state`, `dpp401_dpp_setup`, `dpp401_construct`, `dscl401_calc_lb_num_partitions`, and `dscl401_spl_calc_lb_num_partitions`.
- `dcn401_dpp_funcs` assigns DCN4.01 hooks for scaler, cursor attributes/position, cursor matrix, bias/scale, and setup while keeping several DCN3 color helpers.
- `dcn401_dpp_cap` advertises float DSCL processing, `max_lb_partitions = 63`, and `dscl401_calc_lb_num_partitions`.
- `dpp401_dpp_setup` maps `enum surface_pixel_format` to CNVC hardware format codes, alpha state, 2-bit alpha LUT programming, default color spaces, and post CSC programming.

## Control Flow
- Construction fills `struct dcn401_dpp` with base context, instance, funcs, caps, and generation-specific register metadata.
- Setup resets format-control bits, programs RGB crossbar order, selects hardware pixel format by input surface format, writes alpha and optional alpha-plane state, clears pre-dealpha/re-alpha, and programs post CSC from either caller adjustment or default color matrix.
- Partition calculators mirror DCN3.2 logic but clamp to 64 partitions for DCN4.01.
- `dpp401_read_state` currently reads only `DPP_CLOCK_ENABLE`; other DCN4 state fields are marked TODO.

## Dependencies
- Includes `dm_services.h`, `core_types.h`, `reg_helper.h`, `dcn401/dcn401_dpp.h`, `basics/conversion.h`, `dcn30/dcn30_cm_common.h`, `dcn32/dcn32_dpp.h`, and `dcn35/dcn35_dpp.h`.
- Reuses DCN3 functions such as `dpp3_program_gamcor_lut`, `dpp3_program_post_csc`, `dpp3_set_pre_degam`, and `dpp3_program_cm_bias`.
- Depends on DCN4.01 cursor and scaler implementations from sibling files.

## Integration Points
- Resource construction calls `dpp401_construct` for DCN4.01 DPP instances.
- The vtable connects generic display plane programming to DCN4.01 scaler and cursor code.
- DCN4.2 builds a related DPP implementation using this generation as a base concept and reusing several DCN4.01 functions.

## Risks
- `dpp401_read_state` is incomplete; diagnostics may underreport DCN4 DPP state compared with DCN3.
- Pixel format code mappings are hardware-specific and duplicated with nearby generation setup functions; mismatches can cause incorrect plane interpretation.
- Some vtable entries are intentionally null, including gamut remap and full bypass; callers need generation-aware capability checks.
- Partition constants and clamp limits are shared-looking but generation-specific.

## Test and Build Signals
- Build validates DCN4.01 register metadata, vtable symbols, and reused DCN3/DCN3.5 helpers.
- Runtime tests should cover all mapped surface formats, input CSC adjustment, 2-bit alpha LUT programming, cursor matrix bypass, and DSCL partition limits.
- Debug-state tests should account for the TODO-limited state read.
