# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn30/dcn30_dio_stream_encoder.h

## Purpose
Declares the DCN3.0 stream encoder interface and the large register/mask lists needed for HDMI generic packet slots, DP DSC/PPS, audio, FIFO, DPCS, metadata, and SDP controls.

## Important APIs/Data Structures
- Local shift/mask constants describe RDPCS clock and DPCS TX data-order fields.
- `SE_DCN3_REG_LIST(id)` defines the DCN3 stream encoder register surface.
- `SE_COMMON_MASK_SH_LIST_DCN30(mask_sh)` enumerates fields consumed by DCN3 stream code, including HDMI packets 0-14, DP GSP controls, DSC, AFMT/audio, FIFO, metadata, and DP pixel format fields.
- Prototypes expose constructor, HDMI and DP info packet controls, audio setup/enable, DSC PPS programming, and packet update helpers.

## Control Flow
The header has no runtime execution. It shapes compile-time register tables and exposes functions implemented in `dcn30_dio_stream_encoder.c`, allowing resource code and later DCN generations to reuse DCN3 stream encoder behavior.

## Dependencies
It includes DCN2 stream encoder definitions and relies on core stream encoder, timing, audio, and info-frame structures declared elsewhere in the display stack.

## Integration Points
DCN3 resource tables use these macros to create register, shift, and mask arrays. Derived generations such as DCN314, DCN32, and DCN35 include or mirror this interface to share HDMI packet, DP SDP, audio, DSC PPS, and metadata helpers.

## Risks
The header has a high coupling surface: a mismatch between a field listed here and code using `REG_UPDATE`/`REG_GET` can cause build failures or incorrect packet programming. Packet slots and DP secondary packet indices are externally meaningful and must remain consistent with the C implementation.

## Test/Build Signals
Compiler errors in resource table initialization or missing field names are immediate signals. Runtime signals include successful DSC PPS transmission, HDMI generic packets through packet 14, audio packet setup, dynamic metadata, and DP secondary packet enablement.
