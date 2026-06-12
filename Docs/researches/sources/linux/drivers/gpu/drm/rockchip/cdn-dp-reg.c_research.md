# Research: sources/linux/drivers/gpu/drm/rockchip/cdn-dp-reg.c

## Purpose
This file implements the low-level Cadence DP register and firmware mailbox protocol used by `cdn-dp-core.c`. It loads firmware, drives mailbox commands for DPCD/EDID/link training/video/audio, writes direct APB registers, and calculates DP stream timing parameters.

## Important APIs/data structures
Exported functions include `cdn_dp_set_fw_clk()`, `cdn_dp_clock_reset()`, `cdn_dp_load_firmware()`, `cdn_dp_set_firmware_active()`, `cdn_dp_set_host_cap()`, `cdn_dp_event_config()`, `cdn_dp_get_event()`, `cdn_dp_get_hpd_status()`, `cdn_dp_dpcd_read()`, `cdn_dp_dpcd_write()`, `cdn_dp_get_edid_block()`, `cdn_dp_train_link()`, `cdn_dp_set_video_status()`, `cdn_dp_config_video()`, `cdn_dp_audio_stop()`, `cdn_dp_audio_mute()`, and `cdn_dp_audio_config()`. Internal mailbox helpers send command headers, validate responses, and read payloads.

## Control flow
Clock reset enables/reset-releases the firmware, PHY, packet, audio, cipher, and crypto clock domains. Firmware load writes IRAM/DRAM images, releases the microcontroller, polls `KEEP_ALIVE`, and records firmware version. DPCD/EDID functions send mailbox requests and validate returned module/opcode/size. Link training starts firmware training, polls training events until EQ finishes, then reads negotiated rate/lane status. Video config computes TU size/symbols, writes framer/MSA/timing registers, and starts stream config. Audio config resets SPDIF when needed, configures I2S or SPDIF sample packet paths, and enables audio packets.

## Dependencies
The file depends on register definitions and command opcodes in `cdn-dp-reg.h`, shared state in `cdn-dp-core.h`, Linux polling/delay helpers, MMIO accessors, clocks/resets, and DRM DP helpers for link rate conversion.

## Integration points
All functions are called from `cdn-dp-core.c` during firmware init, HPD detection, sink capability readout, EDID probing, bridge atomic enable, link retraining, and DP audio bridge operations. It is the only layer that directly speaks the Cadence firmware mailbox protocol.

## Risks
Mailbox timeouts are long and can stall hotplug/enable paths. Response validation discards unexpected mailbox contents but firmware desynchronization can still cascade into later failures. Video TU calculation can fail for unsupported clock/lane/rate combinations. Some audio sample-rate/sample-width switch paths rely on recognized inputs and do not initialize every possible value. Direct firmware memory writes assume firmware header sizes are sane and aligned.

## Test/build signals
Build requires matching prototypes in `cdn-dp-reg.h`. Runtime signals include firmware keepalive and version, successful DPCD/EDID mailbox responses, link training completion with nonzero `max_rate` and `max_lanes`, visible video after `CONTROL_VIDEO_VALID`, and audio playback/mute/stop behavior for both I2S and SPDIF paths.
