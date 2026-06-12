# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn35/dcn35_dio_stream_encoder.h

## Purpose
Declares DCN3.5 stream encoder register/mask lists and public constructor/FIFO helpers. It extends the DCN3-era stream encoder field set with DCN35 frontend clock, frontend enable, stream mapping, and pixel-per-cycle reporting fields.

## Important APIs/Data Structures
- Local DPCS shift/mask constants mirror RDPCS clock and data-order fields.
- `SE_DCN35_REG_LIST(id)` enumerates HDMI, DP, DSC, FIFO, metadata, audio, frontend clock/enable, and stream mapper registers.
- `SE_COMMON_MASK_SH_LIST_DCN35(mask_sh)` lists fields used by DCN35 stream code, including `DIG_FE_CLK_CNTL`, `DIG_FE_EN_CNTL`, `STREAM_MAPPER_CONTROL`, TMDS pixel encoding/color format, and FIFO fields.
- `dcn35_dio_stream_encoder_construct()` initializes the runtime object.
- `enc35_disable_fifo()` and `enc35_enable_fifo()` expose FIFO controls.

## Control Flow
The header is declarative. Resource code expands macros for register tables, and runtime code installs the C implementation's stream encoder function table.

## Dependencies
It relies on DCN30/DCN314/DCN32 stream concepts and display core types for stream encoders, VPG, AFMT, timing, and register table structures.

## Integration Points
The macros feed DCN35 resource construction. The exported FIFO helpers are used by the DCN35 C implementation and can be referenced by other generation code if compatible.

## Risks
Frontend clock and enable fields are central to DCN35 behavior; incorrect masks can leave the DIG frontend disabled or make FIFO state unreliable. Stream mapper fields introduce an explicit dependency on resource assignment limits.

## Test/Build Signals
Compile-time signals include register field mismatches. Runtime signals include stream encoder construction, frontend mode/enable, FIFO reset/enable/disable, stream-link mapping, HDMI packet output, DP unblank, and pixel-per-cycle readback.
