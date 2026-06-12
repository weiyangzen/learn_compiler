# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn314/dcn314_dio_stream_encoder.h

## Purpose
Declares the DCN3.14 stream encoder register surface and generation-specific helper prototypes. It is structurally close to DCN3.0 but adds explicit FIFO/input-mode and DCN314 DP blank/unblank entry points.

## Important APIs/Data Structures
- Local shift/mask constants cover RDPCS clock and DPCS TX data swap/order fields.
- `SE_DCN314_REG_LIST(id)` lists stream encoder registers for HDMI packets, DP secondary packets, DSC, FIFO, metadata, and audio.
- `SE_COMMON_MASK_SH_LIST_DCN314(mask_sh)` lists fields used by DCN314 stream code, including DP pixel-per-cycle processing and DIG FIFO controls.
- Prototypes expose constructor, inherited DCN3 packet/audio helpers, DCN314 DVI/HDMI/DP attribute functions, FIFO operations, input mode, state read, ODM combine, and DSC config.

## Control Flow
The header itself only supplies compile-time declarations. Runtime control is in `dcn314_dio_stream_encoder.c`, which binds the declared helpers into a stream encoder function table.

## Dependencies
It includes DCN2/DCN3 stream encoder declarations indirectly through the include chain and relies on display core stream, timing, audio, VPG, AFMT, and encoder state structures.

## Integration Points
Resource code expands the register-list macros for DCN314 instances. Later stream encoder variants, including DCN35, reuse DCN314 helpers for FIFO, DSC, blanking, and input mode behavior.

## Risks
The macro list is broad and must match the C file's `REG_UPDATE` and `REG_GET` usage. FIFO fields are especially important because DCN314 explicitly controls reset, enable, read-start level, and output pixel mode.

## Test/Build Signals
Compile-time signals include missing field names or prototype mismatches. Runtime signals include correct DP unblank, FIFO enable/disable, HDMI packet/audio programming, DSC mode reporting, and two-pixel-per-container behavior.
