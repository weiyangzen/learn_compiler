# Research: sources/linux/drivers/media/platform/mediatek/jpeg/mtk_jpeg_dec_parse.h

## Purpose
Declares the JPEG decoder parse entry point used by the MediaTek JPEG driver.

## Important APIs/Data Structures
Exports `mtk_jpeg_parse`, which fills `struct mtk_jpeg_dec_param` from an in-memory JPEG bitstream and returns a boolean success result.

## Control Flow
This header has no runtime flow. It establishes that callers first provide a virtual source buffer and size, then receive a fully populated decoder parameter object if parsing and hardware parameter derivation both succeed.

## Dependencies
Includes `mtk_jpeg_dec_hw.h`, so users get the decoder parameter definition and the parse prototype together.

## Integration Points
Used by the JPEG core or source-buffer preparation path before calling decoder register setup.

## Risks
The API exposes only success/failure, not why parsing failed. That limits diagnostics for unsupported markers versus corrupt/truncated data.

## Test/Build Signals
Compile users against this header after any decoder parameter changes. Parser tests should verify callers do not use partially filled params after a false return.
