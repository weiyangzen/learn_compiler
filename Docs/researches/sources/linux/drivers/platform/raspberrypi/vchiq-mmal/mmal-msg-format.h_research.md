# Research: sources/linux/drivers/platform/raspberrypi/vchiq-mmal/mmal-msg-format.h

## Purpose
This header defines local and remote MMAL elementary-stream format structures used to configure audio, video, and subpicture ports over VCHIQ.

## Important APIs/Data Structures
- `struct mmal_audio_format` describes channels, sample rate, bits per sample, and block alignment.
- `struct mmal_video_format` describes dimensions, crop rectangle, frame rate, pixel aspect ratio, and color space.
- `struct mmal_subpicture_format` carries x/y offsets.
- `union mmal_es_specific_format` selects the type-specific local format payload.
- `struct mmal_es_format_local` uses native pointers for in-kernel type-specific data and extradata.
- `struct mmal_es_format` uses 32-bit remote pointer fields for the firmware-facing representation.

## Control Flow
The header has no executable control flow. MMAL code populates the local representation, marshals it to the remote representation, and sends it in format get/set messages.

## Dependencies
It includes `linux/math.h` for `struct s32_fract` and `mmal-msg-common.h` for `struct mmal_rect`.

## Integration Points
Port structures in `mmal-msg-port.h` refer to format handles, and MMAL VCHIQ code uses these definitions when negotiating port formats with VideoCore components.

## Risks
The local and remote structures intentionally differ in pointer representation; confusing them can leak host pointers or send invalid firmware addresses. Extradata size and pointer fields require careful bounds checking during message marshalling.

## Test/Build Signals
Build signals are successful inclusion by MMAL message code. Runtime signals include correct audio/video format get/set behavior, preserved crop and frame-rate fields, and valid handling of codec extradata.
