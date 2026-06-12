# Research: sources/linux/arch/powerpc/include/asm/ps3av.h

## Purpose
Defines the binary command protocol and helper API used by the PS3 AV backend for video mode control, audio configuration, monitor discovery, mute/state events, and bundled AV parameter programming.

## Important APIs/data structures
The header is centered on command IDs (`PS3AV_CID_*`), status codes, video and audio mode constants, and a large set of packet layouts such as `struct ps3av_send_hdr`, `struct ps3av_pkt_video_mode`, `struct ps3av_pkt_audio_mode`, `struct ps3av_pkt_av_get_monitor_info`, and `struct ps3av_pkt_avb_param`. Public helper entry points include `ps3av_set_hdr()`, `ps3av_do_pkt()`, command wrappers like `ps3av_cmd_audio_mode()`, and higher-level mode/mute/query helpers such as `ps3av_set_video_mode()` and `ps3av_get_auto_mode()`.

## Control flow
Callers populate a packet header and payload matching one of the command IDs, send it with `ps3av_do_pkt()`, and then inspect returned status or payload fields. Higher-level helpers automate common sequences such as initialization/finalization, monitor probing, bundled AV parameter submission, or translating user-facing mode selections into protocol-specific video/audio command packets.

## Dependencies
The file depends on fixed-width integer types and on an out-of-line transport implementation that can move these packets to the PS3 AV backend. Its packed and flexible-layout structures assume exact binary compatibility with firmware expectations.

## Integration points
It is consumed by PS3 framebuffer, audio, and AV-settings code that must coordinate display modes, HDMI/AVMULTI color space, mute state, monitor EDID-like capabilities, and SPDIF/HDMI audio parameters. The header is effectively the ABI between Linux and the PS3 AV service.

## Risks
This is a protocol definition, so size, packing, and field-order mistakes are immediately dangerous. Several structures contain variable-length or count-governed payload regions, and many constants are transport-specific rather than self-describing, which raises the cost of misuse and version skew.

## Test/build signals
Build signals come from PS3 AV-related drivers compiling these packet definitions unchanged. Runtime confidence requires successful backend initialization, monitor-info queries, stable mode switches, correct audio layout programming, and expected backend status returns for valid and invalid requests.
