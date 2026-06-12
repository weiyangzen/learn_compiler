# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn401/dcn401_dio_stream_encoder.h

## Purpose
This header declares the DCN401 stream encoder constructor, DCN401-specific encoder operations, and the register field mask/shift list used to build DCN401 stream encoder register access tables.

## Important APIs/data structures
- `SE_COMMON_MASK_SH_LIST_DCN401(mask_sh)` enumerates the stream encoder register fields needed by DCN401 code: DP pixel format, HDMI control/infoframe fields, DP secondary packet controls, MSA timing/colorimetry fields, metadata engine fields, DIG frontend clock/enable fields, FIFO controls, and stream mapper controls.
- `dcn401_dio_stream_encoder_construct()` binds a `dcn10_stream_encoder` to DCN401 register tables and function implementations.
- Function declarations expose HDMI, DVI, DP attribute programming, DP unblank, stream enable, input mode, stream-link mapping, read-state, dynamic metadata, and the HDMI/TMDS stream attribute helper.

## Control flow
This file has no executable flow. Its macro is expanded by platform-specific register table definitions, and its declarations are consumed by constructor code and newer generation wrappers such as DCN42 stream encoder code.

## Dependencies
The header includes DCN30 VPG and AFMT definitions, the generic `stream_encoder` interface, and the DCN20 stream encoder base type. It assumes `SE_SF` and the register/field names are defined by generated or ASIC-specific register headers included by users of this macro.

## Integration points
The macro is the bridge between raw register definitions and the `reg_helper` field access used by `dcn401_dio_stream_encoder.c`. The declarations are also integration points for DCN42, which reuses DCN401 DP, DVI, metadata, enable, input-mode, mapping, and read-state behavior.

## Risks
Any missing or renamed field in `SE_COMMON_MASK_SH_LIST_DCN401` can break compilation or cause runtime register programming to target the wrong field. Because the list spans HDMI, DP, metadata, FIFO, and stream mapper blocks, changes must be validated across several protocols rather than one path.

## Test/build signals
The primary signal is successful expansion of DCN401 stream encoder register tables during driver build. Runtime-oriented signals are indirect: HDMI/DP metadata, DP MSA programming, FIFO enable/reset, and stream-link mapping must all work because the implementation relies on the fields declared here.
