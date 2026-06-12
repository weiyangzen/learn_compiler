# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn20/dcn20_dwb.c

## Purpose
This file implements the DCN2 display writeback controller, including capability reporting, converter configuration, enable/disable, update locking, stereo/new-content flags, warmup controls, and scaler setup.

## Important APIs/Data Structures
Important functions are `dwb2_config_dwb_cnv()`, `dwb2_disable()`, `dwb2_is_enabled()`, `dwb2_set_stereo()`, `dwb2_set_new_content()`, `dwb2_set_scaler()`, and `dcn20_dwbc_construct()`. The function table is `dcn20_dwbc_funcs`. Inputs come through `struct dc_dwb_params`, `struct dwb_stereo_params`, `struct dwb_warmup_params`, and the `struct dcn20_dwbc` wrapper.

## Control Flow
Capability reporting marks DCN2.0 as one DWB pipe with DWB support but no WBSCL capability flag. Enable rejects luma scaling when source and destination size differ, enables WB, programs CNV, programs scaler, enables frame capture, and disables warmup. Update repeats CNV/scaler programming under `CNV_UPDATE_LOCK` unless the caller already locked. Disable stops capture, disables WB, and pulses soft reset. Scaler setup programs mode, output size, rounding, clamp, outside-pixel strategy, horizontal and vertical scalar programming, and optional coefficient RAM bank swap.

## Dependencies
The file depends on `reg_helper`, `resource.h`, `dwb.h`, `dcn20_dwb.h`, logging macros, and scaler helpers defined in `dcn20_dwb_scl.c`.

## Integration Points
The generic DWB interface calls this vtable after resource construction. Scaler programming crosses into the sibling scaler implementation. MCIF buffer management is separate from this CNV/WBSCL control path.

## Risks
The enable/update luma-scaling rejection conflicts with later scaler programming, so callers must understand that only chroma/subsampling cases are expected. Lock handling assumes the preexisting lock owner will unlock. Optional coefficient RAM fields are probed by mask value.

## Test/Build Signals
Build requires the scaler helper symbols and all register fields. Runtime signals include successful DWB enable/update/disable, correct rejection of unsupported luma scaling, stable capture enable state, and correct coefficient bank swap on hardware that exposes it.
