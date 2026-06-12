# Research: sources/linux/drivers/gpu/drm/amd/display/include/audio_types.h

## Purpose
Defines display audio data contracts used by AMD display code for DP/HDMI audio timing, DTO setup, PLL information, channel association, and audio output description.

## Important APIs/Data Structures
Important structs are `audio_dp_link_info`, `audio_crtc_info`, `azalia_clock_info`, `audio_pll_info`, `audio_channel_associate_info`, and `audio_output`. Enums include `audio_dto_source` and `audio_payload`. Constants define display-name sizing and `MULTI_CHANNEL_SPLIT_NO_ASSO_INFO`.

## Control Flow
This header contains no executable control flow. It provides typed payloads that other display components fill and consume when programming audio-related hardware or metadata.

## Dependencies
Includes `signal_types.h`, `fixed31_32.h`, and `dc_dp_types.h`. Types referenced include DP link encoding/rate/lane count, color depth, pixel encoding, engine ID, and signal type.

## Integration Points
Audio programming code can combine CRTC timing, DP link state, PLL/DTO details, and output engine/signal identity through `struct audio_output`. Channel-association data maps speaker positions into a 32-bit register-like layout.

## Risks
Several fields use hardware-unit conventions such as 100 Hz, 10 kHz, KHz, and bit-per-pixel values; unit confusion can cause audio clock drift or incorrect infoframes. Bitfield layout in `audio_channel_associate_info` is ABI-sensitive.

## Test/Build Signals
Build failures appear as missing dependent enum/type definitions. Runtime signals would be correct audio DTO programming, channel mapping, audio latency handling, and DP audio behavior under different link rates, MST, DSC, and color formats.
