# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn32/dcn32_dio_stream_encoder.h

## Purpose
Declares the DCN3.2 stream encoder interface and mask list. It reuses much of the DCN3 stream encoder model while exposing DCN32-specific FIFO, DSC, and pixel-per-cycle fields.

## Important APIs/Data Structures
- `SE_COMMON_MASK_SH_LIST_DCN32(mask_sh)` enumerates fields used by DCN32 stream code, including HDMI packet controls, DP secondary packets, DSC mode, DP pixel-per-cycle processing, and DIG FIFO controls.
- `dcn32_dio_stream_encoder_construct()` creates a DCN32 stream encoder object.
- `enc32_enable_fifo()` is exported for FIFO enable sequencing.
- `enc32_stream_encoder_dp_unblank()` is the exported DP unblank override.

## Control Flow
The header is declarative. Resource files use the macros to instantiate register field tables, and runtime construction binds the C implementation's function table.

## Dependencies
It builds on DCN30/DCN20 stream encoder declarations and display core structures for stream encoders, links, and unblank parameters.

## Integration Points
The DCN32 C implementation consumes these masks for register programming. Later generations can reuse exported DCN32 helpers for DP unblank and FIFO behavior if their register model remains compatible.

## Risks
The mask list is tightly coupled to the C file's `REG_UPDATE` and `REG_WAIT` calls. Missing or wrong FIFO fields would affect DP unblank stability. Because DCN32 removed some older fields, accidental reuse of DCN30 assumptions can break DSC or DIG reset behavior.

## Test/Build Signals
Compilation of register tables and function prototypes is the main build signal. Runtime signals include DP stream unblank, FIFO reset/enable, DSC mode state, HDMI packet generation, and two-pixel-per-container handling.
