# Research: sources/linux/drivers/gpu/drm/amd/display/dc/optc/dcn42/dcn42_optc.h

## Purpose
This header defines DCN42 OPTC mask/shift fields and declares the DCN42-specific timing-generator helpers.

## Important APIs/Data Structures
- `OPTC_COMMON_MASK_SH_LIST_DCN42(mask_sh)` lists fields for OTG timing, update locks, current master state, OPTC/RSMU underflow, split CRC data registers, GSL, ODM, DRR, P-state, pipe-update, PWA frame sync, interrupt destination, and OPTC FCGC.
- Public helpers include `dcn42_timing_generator_init()`, PWA enable/disable, TG init, underflow clear/status, CRTC disable, and lock double-buffer enable.

## Control Flow
The header provides compile-time register-field table macros and function declarations only. The macro is expanded by DCN42 resource initialization, then `dcn42_optc.c` uses the fields through register helper macros.

## Dependencies
It includes `dcn10/dcn10_optc.h` and depends on `SF` plus generated DCN42 register constants. The function prototypes depend on shared timing-generator types and `struct otc_pwa_frame_sync`.

## Integration Points
This header is the field contract for DCN42 OPTC hardware programming. It supports reused DCN401/DCN35 helpers and DCN42-only PWA, RSMU underflow, split CRC, and double-buffer fields.

## Risks
Because DCN42 reuses older helper functions, this field list must cover both DCN42-specific accesses and inherited DCN401/DCN35 accesses. Incorrect CRC field mapping can return wrong channel signatures. Missing RSMU fields would make underflow status incomplete.

## Test/Build Signals
Build signals include successful DCN42 register table initialization and source compilation. Runtime signals include correct PWA frame-sync register updates, RSMU underflow clear/status, split CRC capture, and successful inherited ODM/DRR/global-sync operations.
