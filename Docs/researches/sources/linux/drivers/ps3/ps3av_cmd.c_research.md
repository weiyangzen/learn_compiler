# Research: sources/linux/drivers/ps3/ps3av_cmd.c

## Purpose
`ps3av_cmd.c` builds and sends the low-level PS3 AV backend command packets used by `ps3av.c`. It translates Linux-visible video/audio parameters into PS3 AV/VUART packet formats and exposes helpers for init/finish, mute, HDMI mode, video mode, audio mode, AVB bundling, hardware configuration, and monitor info queries.

## Important APIs/Data Structures
- Conversion tables map video color spaces and VIDs to AV backend encodings, video formats to order/format values, audio sampling rates to MCLK values, and HDMI audio N/CTS-style parameters.
- Packet builder APIs include `ps3av_cmd_set_av_video_cs()`, `ps3av_cmd_set_video_mode()`, `ps3av_cmd_set_av_audio_param()`, and `ps3av_cmd_set_audio_mode()`.
- Packet sender APIs include `ps3av_cmd_init()`, `ps3av_cmd_fin()`, `ps3av_cmd_av_video_mute()`, `ps3av_cmd_av_video_disable_sig()`, `ps3av_cmd_av_tv_mute()`, `ps3av_cmd_enable_event()`, `ps3av_cmd_av_hdmi_mode()`, `ps3av_cmd_video_format_black()`, `ps3av_cmd_av_audio_mute()`, `ps3av_cmd_audio_mode()`, `ps3av_cmd_audio_mute()`, `ps3av_cmd_audio_active()`, `ps3av_cmd_avb_param()`, `ps3av_cmd_av_get_hw_conf()`, and `ps3av_cmd_video_get_monitor_info()`.
- `ps3av_mode_cs_info[]` is exported as the default audio channel-status byte array.

## Control Flow
Most helpers zero a packet struct, fill command-specific fields, call `ps3av_do_pkt()` with the proper CID and send length, then call `get_status()` and log command-specific failures. Packet builders only populate memory supplied by an AVB aggregate buffer and return the packet size so callers can append multiple subcommands. Audio setup converts user channel/sample/word/source arguments into enable masks, serial maps, speaker layouts, channel status, bitstream pass-through behavior, and HDMI AV audio parameters. `ps3av_cmd_avb_param()` additionally serializes access with `ps3_gpu_mutex` around the AVB command.

## Dependencies
The file depends on `asm/ps3av.h` packet structures/constants, `asm/ps3.h`, PS3 GPU locking from `asm/ps3gpu.h`, and the `ps3av_do_pkt()`/`ps3av_set_hdr()` transport helpers provided by `ps3av.c`. Firmware-version gating uses `ps3_compare_firmware_version()` for HDMI range/color options.

## Integration Points
`ps3av.c` uses this file for all backend command emission. The PS3 GPU mutex protects AVB programming that coordinates video state with GPU-facing output. The exported `ps3av_mode_cs_info` can be adjusted by audio-side code before audio mode construction.

## Risks
Several converters silently fall back to RGB/480p/default layouts after logging, which can hide invalid input. `ps3av_cnv_ns()` indexes the 44 kHz table entry even after validating other sample rates, which is a detail worth preserving or auditing if behavior changes. AVB buffer appenders depend on caller-provided length accounting and packet maximums. HDMI range/color options are firmware-gated, so behavior differs across PS3 firmware versions.

## Test/Build Signals
Compile coverage should catch packet structure drift against `asm/ps3av.h`. Runtime signals include command status logs per CID, successful AVB packet mode switch, working mute/unmute and audio active transitions, and no GPU mutex lock ordering warnings when video mode changes run concurrently with graphics activity.
