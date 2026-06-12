# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn42/dcn42_dio_stream_encoder.h

## Purpose
This header declares the DCN42 stream encoder constructor and a small set of exported DCN42 helpers, and defines the DCN42 stream encoder register field mask/shift list.

## Important APIs/data structures
- `SE_COMMON_MASK_SH_LIST_DCN42(mask_sh)` enumerates register fields for DP pixel format, HDMI controls, HDMI and DP packet controls, DP timing and MSA registers, metadata engine controls, DIG frontend enable/clock/FIFO/mapper fields, and APG audio mux/clock fields.
- `dcn42_dio_stream_encoder_construct()` creates a DCN42 stream encoder over `dcn10_stream_encoder`.
- `enc42_se_enable_audio_clock()` and `enc42_reset_hdmi_stream_attribute()` are exported helpers implemented in the DCN42 `.c` file.

## Control flow
The header has no executable flow. The mask/shift macro is expanded by register table definitions, while constructors and helpers are called by resource construction and stream/audio code.

## Dependencies
The header includes DCN30 VPG, the generic stream encoder interface, and DCN20 stream encoder base definitions. It depends on `SE_SF` and generation-specific register names from including contexts.

## Integration points
The field list is the contract used by `reg_helper` macros in the DCN42 stream encoder. It also exposes the constructor to DC resource code and audio/HDMI reset helpers to code that needs generation-specific APG or HDMI control.

## Risks
The DCN42 list is close to but not identical to DCN401, especially around HDMI infoframe line control and APG audio fields. Accidentally sharing the wrong field list would produce subtle audio, packet, or HDMI reset failures even when core DP paths compile.

## Test/build signals
Successful driver compilation with DCN42 enabled verifies macro field names and declarations. Runtime signals include APG audio clock control, HDMI reset behavior, DP/HDMI infoframe programming, FIFO control, and stream-to-link mapper operation.
