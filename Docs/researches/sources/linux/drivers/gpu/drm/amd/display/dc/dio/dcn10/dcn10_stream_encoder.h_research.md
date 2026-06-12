# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn10/dcn10_stream_encoder.h

## Purpose
This header defines the DCN10 stream encoder register map, field lists, concrete object, and exported stream/audio helper functions. It also carries shared field definitions extended by DCN20, DCN30, DCN31, DCN35, and DCN4-era stream encoders.

## Important APIs/Data Structures
`SE_COMMON_DCN_REG_LIST` and `SE_DCN_REG_LIST` enumerate AFMT, HDMI, DP, DIG, and audio-related registers. `struct dcn10_stream_enc_registers` includes packet, timing, DSC, metadata, FIFO, and audio registers across generations. `struct dcn10_stream_encoder_shift` and mask equivalents combine DCN1.0 and later field lists. `struct dcn10_stream_encoder` embeds `struct stream_encoder base`.

## Control Flow
The header has no executable control flow. It defines the function prototypes implemented in the C file and reused by DCN20.

## Dependencies
It includes `stream_encoder.h` and relies on generated register macros and display/audio type definitions from the wider AMD Display Core.

## Integration Points
Resource code uses the register-list macros to create per-engine register tables. Stream encoder users call the declared helpers through `struct stream_encoder_funcs` or directly from generation-specific subclasses.

## Risks
The register struct includes fields not used by DCN10 itself but required by later generations, making it a shared compatibility surface. Macro field-list changes can break derived stream encoders even when DCN10 builds locally.

## Test/Build Signals
Build signals include generated register symbol availability and successful compilation of DCN10/DCN20 stream encoder users. Runtime tests should cover DP/HDMI/DVI stream setup, generic packet programming, audio, FIFO state, and derived-generation DSC/metadata users.
