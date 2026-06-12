# Research: sources/linux/drivers/gpu/drm/amd/display/dc/optc/dcn35/dcn35_optc.c

## Purpose
This file implements the DCN 3.5 OPTC timing-generator variant, adding enhanced CRC handling, long-vtotal support, fine-grain clock-gating setup, and DCN35-specific disable/ODm behavior on top of prior DCN helpers.

## Important APIs/Data Structures
- `dcn35_timing_generator_init()` installs `dcn35_tg_funcs`, sets max frame count, and applies OPTC fine-grain clock-gating debug policy.
- `optc35_get_crc()` reads either 32-bit CRC registers when present or legacy 16-bit CRC registers.
- `optc35_configure_crc()` programs CRC windows for engine 0 or 1, optional CRC window double buffering, and optional polynomial selection.
- `optc35_set_drr()` and `optc35_set_long_vtotal()` program DRR and extended vertical total stop/timer registers.
- `optc35_wait_otg_disable()` and `dcn35_timing_generator_set_fgcg()` provide disable wait and FCGC controls.

## Control Flow
Enable and ODM combine follow the DCN32-style flow, while disable also waits for `OTG_CURRENT_MASTER_EN_STATE` and clears underflow. CRC configuration first requires an enabled TG, clears CRC on disable/reset, writes selected window bounds, enables CRC selection, and then writes polynomial mode if supported. Long-vtotal handling either disables DRR state, clamps min/max to the hardware max counter, or programs stop/timer registers to extend the effective vtotal.

## Dependencies
The file includes DCN35, DCN30, DCN31, and DCN32 OPTC headers plus `reg_helper.h`, `dc.h`, `dcn_calc_math.h`, and `dc_dmub_srv.h`. It reuses many common `optc1/2/3` helpers and DCN32 ODM bypass/manual timing helpers.

## Integration Points
The vtable serves timing-generator callers for DCN35 hardware. CRC functions integrate with display CRC capture and diagnostics. Long-vtotal and DRR paths integrate with VRR and low-refresh behavior. FCGC setup is controlled by `dc->debug.enable_fine_grain_clock_gating.bits.optc`.

## Risks
CRC register selection depends on nonzero mask fields for both CRC engines; bad masks can select the wrong read path. `optc35_set_drr()` returns early on null params, unlike older disable semantics, so callers must use the expected API path to clear DRR. Long-vtotal variable-rate mode asserts if `vertical_total_min` exceeds the hardware counter maximum. FCGC toggling can expose hardware timing issues.

## Test/Build Signals
Build signals include availability of CRC1, readback, vcount stop, and FCGC fields. Runtime signals include correct CRC capture in CRC16 and CRC32 modes, no underflow after disable, working extended vtotal timing, and stable operation with OPTC fine-grain clock gating enabled and disabled.
