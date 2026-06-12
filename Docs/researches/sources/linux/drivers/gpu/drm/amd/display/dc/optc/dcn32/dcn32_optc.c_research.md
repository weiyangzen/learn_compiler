# Research: sources/linux/drivers/gpu/drm/amd/display/dc/optc/dcn32/dcn32_optc.c

## Purpose
This file implements the DCN 3.2 OPTC timing-generator vtable and hardware-specific behavior for ODM combine/bypass, ODM double-buffer waits, phantom OTG handling, and DMUB-aware DRR manual triggering.

## Important APIs/Data Structures
- `dcn32_timing_generator_init()` installs `dcn32_tg_funcs` and timing constraints.
- `optc32_set_odm_combine()` programs memory selection and input segments for 2- or 4-way ODM.
- `optc32_get_odm_combine_segments()` decodes `OPTC_NUM_OF_INPUT_SEGMENT` into 1, 2, 4, or invalid.
- `optc32_wait_odm_doublebuffer_pending_clear()` waits for horizontal timing division double-buffer updates to drain.
- `optc32_setup_manual_trigger()` and `optc32_set_drr()` use DMUB FAMS support when available, otherwise program OTG trigger fields directly.

## Control Flow
ODM combine calculates active width, maps it to required memory instances, writes memory and source selectors, then sets segment width and horizontal timing division. Enable selects the current OPP, enables VTG, and enables OTG through a sequenced update. Disable clears segment selectors and memory config before disabling OTG/VTG and waiting for clock idle. DRR writes optional mid totals and min/max values, then delegates manual-trigger setup to either DMUB or register programming.

## Dependencies
The file includes DCN32, DCN30, and DCN31 OPTC headers, `reg_helper.h`, `dc.h`, `dcn_calc_math.h`, and `dc_dmub_srv.h`. It reuses `optc1_*`, `optc2_*`, `optc3_*`, and DCN31 readback helpers in the function table.

## Integration Points
The function table is used by display core timing-generator callers. ODM segment query and double-buffer wait support higher-level ODM transition sequencing. DMUB DRR trigger programming integrates with firmware-assisted memory-clock switching and FAMS behavior.

## Risks
`OPTC_NUM_OF_INPUT_SEGMENT` value 2 is reserved and reported as invalid; callers must handle `-1`. DMUB/manual trigger selection depends on `dc->caps.dmub_caps.mclk_sw` and `debug.disable_fams`. Disable waits use a longer timeout than prior versions; timeout symptoms indicate OTG state-machine issues. ODM memory allocation assumes fixed 2048-pixel memory units.

## Test/Build Signals
Build signals include available DCN32-specific fields such as `OPTC_DOUBLE_BUFFER_PENDING` and `OTG_H_TIMING_DIV_MODE_DB_UPDATE_PENDING`. Runtime signals include successful ODM transition waits, correct segment count readback, working FAMS/non-FAMS DRR behavior, and stable phantom OTG disable.
