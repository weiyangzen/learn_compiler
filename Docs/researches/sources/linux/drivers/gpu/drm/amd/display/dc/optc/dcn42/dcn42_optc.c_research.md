# Research: sources/linux/drivers/gpu/drm/amd/display/dc/optc/dcn42/dcn42_optc.c

## Purpose
This file implements the DCN 4.2 OPTC timing-generator variant by reusing DCN401/DCN35 behavior and adding DCN42-specific CRC register layout, PWA frame sync, RSMU underflow handling, double-buffer initialization, and lock timing.

## Important APIs/Data Structures
- `dcn42_timing_generator_init()` installs `dcn42_tg_funcs`, sets limits, and applies OPTC FCGC policy.
- `optc42_get_crc()` reads split R/G/B CRC data registers for CRC engine 0 or 1.
- `optc42_enable_pwa()` and `optc42_disable_pwa()` control OTG PWA frame sync when debug policy enables it.
- `optc42_clear_optc_underflow()` and `optc42_is_optc_underflow_occurred()` include both normal OPTC and RSMU underflow registers.
- `optc42_tg_init()` and `optc42_lock_doublebuffer_enable()` set timing double-buffer mode, clear underflow, and program update-lock windows.

## Control Flow
Most vtable operations point to DCN401, DCN35, or common OPTC helpers. DCN42 initialization sets the vtable and FCGC state. TG init enables timing double buffering and clears underflow. Disable calls the DCN401 disable sequence and then clears both underflow sources. PWA enable checks for a non-null parameter and a debug flag before programming frame-sync mode and line offset.

## Dependencies
The file includes DCN42, DCN30, DCN31, DCN32, DCN35, and DCN401 OPTC headers, plus `reg_helper.h`, `dc.h`, `dcn_calc_math.h`, `dc_dmub_srv.h`, and `dc_trace.h`. It uses `TRACE_OPTC_LOCK_UNLOCK_STATE` for lock tracing.

## Integration Points
The vtable connects DCN42 hardware to display core timing-generator callers while reusing DCN401 DRR/ODM/global-sync and DCN35 CRC configuration/long-vtotal pieces. PWA frame sync integrates with OTG frame synchronization features controlled by debug flags. RSMU underflow integration improves underflow reporting and clearing.

## Risks
The CRC read path uses DCN42 split registers and must match mask names exactly. PWA programming is gated by debug state, so feature validation must account for disabled behavior. `optc42_lock_doublebuffer_enable()` computes `h_blank_start - 201`; unusual timings with small blanking could underflow unsigned programming. RSMU underflow must be cleared together with standard underflow to avoid stale status.

## Test/Build Signals
Build signals include availability of PWA frame-sync, RSMU underflow, split CRC, and timing double-buffer pending fields. Runtime signals include correct CRC reads from engines 0/1, underflow clear/status behavior, PWA frame-sync enable/disable, lock/unlock trace events, and stable inherited FAMS/ODM behavior.
