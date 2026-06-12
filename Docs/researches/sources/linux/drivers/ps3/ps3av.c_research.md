# Research: sources/linux/drivers/ps3/ps3av.c

## Purpose
`ps3av.c` is the high-level PS3 AV backend driver. It owns the singleton `struct ps3av`, opens the AV virtual UART device, discovers attached AV ports and regional defaults, chooses an initial video mode, and exports the PS3 video/audio control API used by framebuffer and audio code.

## Important APIs/Data Structures
- `struct ps3av` holds the driver mutex, deferred video-mode work, completion gate, PS3 system bus device, hardware configuration reply, AV/SPDIF/head port arrays, current/old mode IDs, and the shared VUART receive buffer.
- `video_mode_table[]` maps PS3AV mode IDs to color space, framebuffer format, backend VID, aspect ratio, and resolution.
- `cmd_table[]`, `ps3av_search_cmd_table()`, and `ps3av_parse_event_packet()` validate supported command IDs and skip asynchronous AV events while waiting for replies.
- Exported APIs include `ps3av_do_pkt()`, `ps3av_set_video_mode()`, `ps3av_get_auto_mode()`, `ps3av_get_mode()`, `ps3av_video_mode2res()`, `ps3av_video_mute()`, `ps3av_audio_mute_analog()`, `ps3av_audio_mute()`, and `ps3av_set_audio_mode()`.

## Control Flow
Probe allocates `ps3av`, initializes locking/work/completion state, derives PAL/NTSC/RGB region from the PS3 OS area, sends AV initialization packets, reads hardware configuration, applies the `video=safe` option, chooses auto mode from HDMI monitor info or AV multi defaults, sets mode, enables events, and binds drvdata. Packet I/O enters through `ps3av_do_pkt()`: it locks the singleton mutex, validates command size and ID, stamps a header, writes to VUART, loops over VUART reads until non-event reply, verifies reply CID/version, copies the reply back into the caller packet, and unlocks. Video mode changes are serialized with a completion and executed in `ps3avd()` work after muting/disabling outputs; the continuation handles VESA priming, HDCP mode toggling, AVB packet emission, delay, and unmute. Audio mode setup mutes, deactivates audio, programs per-port audio modes and HDMI AV audio parameters, then unmutes/reactivates.

## Dependencies
This file depends on PS3 platform firmware/system bus helpers (`asm/ps3.h`, `asm/firmware.h`, `ps3_os_area_get_av_multi_out()`), the PS3AV command ABI (`asm/ps3av.h`), VUART transport from `vuart.h`, video command-line parsing (`video_get_options()`), and packet helper functions implemented in `ps3av_cmd.c`.

## Integration Points
It registers as a `ps3_vuart_port_driver` for the AV backend VUART device and exports AV control symbols to other PS3 drivers. It consumes monitor EDID-like data through PS3AV backend commands and interacts with GPU-facing mode programming indirectly via `ps3av_cmd_avb_param()` in `ps3av_cmd.c`.

## Risks
The driver is singleton-based and many exported helpers assume `ps3av` exists, so caller ordering matters. VUART read timeout, unexpected event storms, or truncated packet sizes can block or fail mode changes. Monitor quirks and automatic mode selection are conservative but fragile around malformed monitor names/capabilities. Video mode changes rely on sleeps and a completion-backed work item; missed completion or backend failure can stall future mode changes.

## Test/Build Signals
Build requires PS3 platform/VUART and PS3AV definitions. Useful signals are successful probe logs, AV init/get-hw-conf responses, `/dev/fb` mode changes through exported APIs, monitor-info debug output, absence of timeout warnings from `ps3av_vuart_read()`, and successful unload/removal path with work flushed and AV finished.
