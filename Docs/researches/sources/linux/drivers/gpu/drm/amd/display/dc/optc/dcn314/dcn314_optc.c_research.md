# Research: sources/linux/drivers/gpu/drm/amd/display/dc/optc/dcn314/dcn314_optc.c

## Purpose
This file provides the DCN 3.1.4 OPTC timing-generator implementation, adapting DCN31 behavior for DCN314 ODM memory sizing, ODM bypass, phantom CRTC handling, and horizontal timing division manual control.

## Important APIs/Data Structures
- `dcn314_timing_generator_init()` installs `dcn314_tg_funcs` and timing constraints.
- `optc314_set_odm_combine()` computes an ODM memory mask from total active width and programs 2- or 4-segment ODM combine.
- `optc314_set_odm_bypass()` restores one input segment, clears unused segment selectors, sets horizontal timing division, and clears ODM memory selection.
- `optc314_enable_crtc()`, `optc314_disable_crtc()`, and `optc314_phantom_crtc_post_enable()` control OTG/VTG enable and disable waits.
- `optc314_set_h_timing_div_manual_mode()` toggles `OTG_H_TIMING_DIV_MODE_MANUAL`.

## Control Flow
Initialization assigns a function table that mostly reuses DCN1/2/3 helpers plus DCN31 DRR and readback helpers. ODM combine computes active width as `segment_width * opp_cnt`, maps that to 2/4/6 memory instances, writes source segment selectors, updates segment width, and sets timing division to `opp_cnt - 1`. Enable and disable follow the standard VTG-first enable and OTG/VTG disable pattern, while phantom post-enable immediately disables OTG after a phantom pipe has been brought up.

## Dependencies
The file includes DCN314, DCN30, and DCN31 OPTC headers, `reg_helper.h`, `dc.h`, and `dcn_calc_math.h`. It depends on common helpers such as `optc1_*`, `optc2_*`, `optc3_*`, and `optc31_*`.

## Integration Points
The vtable is consumed through `struct timing_generator` by display resource and hardware sequencing paths. ODM combine/bypass integrate with resource decisions about OPP allocation. Phantom CRTC callbacks support phantom pipe or low-power paths. Manual timing division is used by higher-level ODM update sequencing.

## Risks
The memory-mask logic assumes the documented display-width thresholds and an `opp_cnt` of 2 or 4. Disable does not clear ODM source selection or memory config, unlike some later versions, so callers must understand the intended hardware state. Function-table reuse means DCN314 inherits DCN31 DRR and readback assumptions.

## Test/Build Signals
Build signals include function-table member compatibility and register field availability. Runtime signals include correct 4K/8K/12K ODM combine behavior, stable phantom OTG disable, no OTG busy timeout on disable, and working DRR via inherited DCN31 paths.
