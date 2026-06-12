# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn31/dcn31_apg.c

## Purpose
This file implements DCN31 APG operations for enabling/disabling the audio packet generator and setting up DisplayPort audio routing.

## Important APIs/Data Structures
The public constructor is `apg31_construct`. The local function table `dcn31_apg_funcs` exposes `se_audio_setup`, `enable_apg`, and `disable_apg`. `apg31_se_audio_setup` accepts an AZ audio instance and `struct audio_info`, though the AZ instance is unused here.

## Control Flow
`apg31_enable` asserts APG reset, waits for reset done, deasserts reset, waits again, then sets `APG_ENABLE`. `apg31_disable` clears `APG_ENABLE`. Audio setup asserts a non-null `audio_info`, returns if it is null, programs DP audio stream id 0, enables all debug audio channels with `0xFF`, and clears forced APG memory power off.

## Dependencies
It depends on `dc_bios_types.h`, `hw_shared.h`, `dcn31_apg.h`, and `reg_helper.h`. Register access uses the common AMD Display register helper macros.

## Integration Points
APG is a generic object with a function table declared in the header. DCN31 stream/audio setup code can use these callbacks when APG exists as an audio packet source.

## Risks
Reset waits use a fixed retry count of 10 and have no explicit error path. Audio setup ignores `az_inst` and hard-codes stream id 0, matching DisplayPort's single audio stream assumption but limiting reuse for other modes.

## Test/Build Signals
Build requires `APG_*` fields from the header. Runtime signals include APG reset completion, `APG_ENABLE` transitions, and DP audio output after channel enable and memory-power force clearing.
