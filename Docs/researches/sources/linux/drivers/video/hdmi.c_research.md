# Research: sources/linux/drivers/video/hdmi.c

## Purpose
This file provides common HDMI infoframe helpers for kernel display drivers. It initializes, validates, packs, logs, and unpacks AVI, SPD, Audio, Vendor, and DRM infoframes, including checksum generation and DisplayPort SDP packing for HDMI audio infoframes.

## Important APIs/Data Structures
Exported APIs include per-type init/check/pack helpers such as `hdmi_avi_infoframe_init()`, `hdmi_spd_infoframe_pack()`, `hdmi_audio_infoframe_pack_for_dp()`, `hdmi_vendor_infoframe_pack()`, `hdmi_drm_infoframe_unpack_only()`, plus generic `hdmi_infoframe_pack_only()`, `hdmi_infoframe_pack()`, `hdmi_infoframe_log()`, and `hdmi_infoframe_unpack()`. Data structures come from `<linux/hdmi.h>` and include `union hdmi_infoframe`, per-type structs, vendor unions, and `struct dp_sdp`.

## Control Flow
Each infoframe type has an init routine that zeros the struct and sets type/version/length defaults. Check routines validate fixed fields and type-specific constraints; vendor check also computes dynamic length from VIC/3D state. Pack routines validate, ensure the output buffer is large enough, zero the buffer, write header and payload bytes, and set checksum byte 3. Generic pack dispatches by `frame->any.type`. Logging dispatches by type and prints human-readable enum names. Unpack validates header, size, and checksum, initializes the target struct, then decodes payload fields; DRM also has a payload-only unpack path for CTA-861-G data bytes.

## Dependencies
The code depends on Linux HDMI UAPI/internal definitions, DRM DisplayPort SDP definitions, exported symbol infrastructure, device logging, endian-neutral byte packing, and standard errno returns.

## Integration Points
Display drivers use these helpers to produce controller register payloads and parse received or cached infoframes. Audio-over-DisplayPort paths use `hdmi_audio_infoframe_pack_for_dp()` to translate HDMI audio metadata into a DP secondary data packet.

## Risks
Most checks validate structural fields but not every semantic enum combination. Generic pack warns on bad types, which can be noisy if caller input is untrusted. Manual byte offsets are dense and sensitive to HDMI/CTA spec changes. Logging for AVI bar values prints top/bottom in a duplicated argument sequence before left/right, suggesting output text should be treated as diagnostic rather than authoritative.

## Test/Build Signals
Build signals are many `EXPORT_SYMBOL` entries and inclusion by display drivers. Good tests would round-trip pack/unpack for each type, verify checksum zero-sum behavior, check `-ENOSPC` on short buffers, validate vendor dynamic lengths, and cover malformed headers/checksums.
