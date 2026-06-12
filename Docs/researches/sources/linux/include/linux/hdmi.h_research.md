# Research: sources/linux/include/linux/hdmi.h

## Purpose
This header defines HDMI and related DisplayPort infoframe data structures, enums, and packing/checking APIs.

## Important APIs/Data Structures
Enums cover packet and infoframe types, colorspace, scan mode, colorimetry, aspect ratios, quantization, content type, HDR EOTF/metadata, SPD source device info, audio coding/sample formats, 3D structure, and vendor data. Structures model AVI, DRM/HDR, SPD, audio, vendor, and union infoframes. APIs initialize, validate, pack, unpack, and log infoframes, including DP SDP packing for audio.

## Control Flow
Display drivers initialize a typed infoframe, fill fields from mode/audio/HDR/vendor state, call check functions, then pack the infoframe into a hardware buffer. Generic pack/unpack uses the common header in `union hdmi_infoframe` to dispatch by type.

## Dependencies
The header depends on Linux types, device logging support, and a forward-declared `struct dp_sdp` for DisplayPort audio infoframe conversion.

## Integration Points
DRM/display bridge, encoder, and audio integration code use these helpers to program HDMI/DP metadata packets for video timing, color, HDR, source product, audio, and vendor-specific 3D/VIC data.

## Risks
Buffer sizes must include `HDMI_INFOFRAME_HEADER_SIZE` and match type-specific lengths. Some enum values are standard-defined and reserved values must be handled carefully. Packed bytes must match CEA/CTA/HDMI specifications for sink interoperability.

## Test/Build Signals
Build signals include display driver users and HDMI helper implementation. Runtime signals include successful infoframe checks, correct packed lengths/checksums, unpack round trips for DRM infoframes, and expected sink behavior for HDR/audio/color metadata.
