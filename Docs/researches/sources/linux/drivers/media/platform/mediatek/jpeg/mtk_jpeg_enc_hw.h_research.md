# Research: sources/linux/drivers/media/platform/mediatek/jpeg/mtk_jpeg_enc_hw.h

## Purpose
Declares MediaTek JPEG encoder register definitions, quality constants, and hardware helper APIs.

## Important APIs/Data Structures
Defines interrupt, control, reset, YUV format, quality, register-offset, and 34-bit extension constants. `struct mtk_jpeg_enc_qlt` maps user quality thresholds to hardware register values. Function prototypes expose reset, file-size calculation, start, source setup, destination setup, and encode parameter setup.

## Control Flow
No executable flow exists here. Callers are expected to reset/configure addresses/configure parameters/start, then handle IRQ completion through the implementation file.

## Dependencies
Includes videobuf2 core and `mtk_jpeg_core.h` for `struct mtk_jpeg_ctx`.

## Integration Points
Used by JPEG core scheduling and by `mtk_jpeg_enc_hw.c` as the shared register/API contract.

## Risks
The typo `JEPG_ENC_YUV_FORMAT_NV21` is part of the local constant surface. Register offsets and bit masks are hardware ABI; changing them requires SoC documentation and runtime validation.

## Test/Build Signals
Build failures in encoder users catch prototype drift. Runtime validation should check interrupt done bit handling, quality selection, and destination payload computation.
