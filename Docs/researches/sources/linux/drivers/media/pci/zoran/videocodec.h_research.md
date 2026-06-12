# Research: sources/linux/drivers/media/pci/zoran/videocodec.h

## Purpose
This header defines the internal codec/master interface used by the Zoran driver to bind MJPEG codecs and video front ends to the ZR36057/ZR36067 PCI controller.

## Important APIs/Data Structures
It declares codec directions (`CODEC_DO_COMPRESSION`, `CODEC_DO_EXPANSION`), capability flags (`CODEC_FLAG_JPEG`, `CODEC_FLAG_VFE`, `CODEC_FLAG_ENCODER`, `CODEC_FLAG_DECODER`, and others), codec types (`CODEC_TYPE_ZR36050`, `CODEC_TYPE_ZR36016`, `CODEC_TYPE_ZR36060`), control command IDs, JPEG marker payload structs, `struct tvnorm`, `struct vfe_settings`, `struct vfe_polarity`, `struct videocodec`, and `struct videocodec_master`.

## Control Flow
The header has no executable flow, but callback layout defines runtime dispatch. Masters provide `readreg()` and `writereg()`. Codecs provide `setup()`, `unset()`, `set_mode()`, `set_video()`, `control()`, and optional interrupt/image callbacks. Inline helpers convert codec/master objects back to `struct zoran`.

## Dependencies
It includes Linux debugfs and videodev2 declarations, then includes `zoran.h` near the bottom for the inline conversion helpers. This circular-looking relationship works because `zoran.h` includes `zr36057.h` before exposing the driver state and because the inline helpers require the concrete `struct zoran` layout.

## Integration Points
Codec files `zr36016.c`, `zr36050.c`, and `zr36060.c` implement this API. `videocodec.c` registers and attaches codec instances. `zoran_card.c` constructs `struct videocodec_master` objects with card-specific guest-bus read/write callbacks.

## Risks
The API is device-private and assumes strong master/slave coupling. `set_data` style payloads are expressed as untyped `void *` with explicit `size`, so command handlers must validate sizes carefully. The header contains legacy comments and broad flags for codecs not implemented in this file set, which can obscure the small set actually used.

## Test/Build Signals
Compilation validates callback prototypes across all codec implementations. Runtime validation is successful codec setup, JPEG quality/marker control handling, and correct mode/video programming through indirect callback calls.
