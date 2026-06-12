# Research: sources/linux/drivers/gpu/drm/mediatek/mtk_dp.c

## Purpose

This file implements the MediaTek DisplayPort/eDP transmitter driver. It provides a DRM bridge, AUX channel, HPD handling, link training, PHY calibration/configuration, video timing and color programming, optional HDMI-codec audio support, runtime PM, and platform-driver registration.

## Important APIs/Data Structures

- `struct mtk_dp` is the main runtime object. It stores bridge/AUX/connector state, regmap, PHY, IRQ/debounce state, link capabilities, training state, current video/audio configuration, calibration data, and audio codec callback state.
- `struct mtk_dp_data` provides SoC/port data: connector type, secure monitor command, eFuse format table, audio capability, hblank audio-packet behavior, and audio divider bits.
- `struct mtk_dp_train_info`, `struct mtk_dp_info`, `struct mtk_dp_audio_cfg`, and `struct mtk_dp_efuse_fmt` isolate link training, video mode, audio parameters, and calibration extraction.
- Key API surfaces are `drm_bridge_funcs`, `drm_dp_aux.transfer`, threaded IRQ handlers, HDMI codec ops, and the platform driver.
- Register access is wrapped by `mtk_dp_read`, `mtk_dp_write`, `mtk_dp_update_bits`, and `mtk_dp_bulk_16bit_write`.

## Control Flow

- Probe allocates a DRM bridge-backed `struct mtk_dp`, parses MMIO/regmap, lane count, and max link rate from device tree, requests HPD IRQs for full DP, initializes the AUX object, registers optional audio codec, registers a synthetic DP PHY device, configures bridge type, and adds either an eDP bridge/panel via AUX bus or a full DisplayPort bridge with detect/EDID/HPD ops.
- Bridge attach registers the AUX channel, powers on the block, attaches a downstream bridge if present, and enables HPD IRQs for full DP.
- AUX transfers validate command type, split large messages into DP AUX payload-sized transactions, program command/address/length/FIFO registers, wait for completion or timeout, and copy read data back from the hardware FIFO.
- HPD top-half records hardware/software IRQ status, updates cable state, and wakes the thread. The thread notifies DRM, handles unplug cleanup, powers AUX/panel on plug, parses DPCD capabilities, and runs link training.
- Link training reads sink capabilities, selects TPS pattern, configures lanes/link rate/PHY, runs clock recovery and channel equalization with retry/downscale loops, then enables scrambling and enhanced frame mode.
- Atomic enable trains eDP if needed, programs MSA/video color, unmutes video, configures audio if EDID audio data is present, and updates codec plugged status. Atomic disable mutes video/audio, powers eDP AUX off when relevant, resets SDP, and leaves the sink muted.

## Dependencies

- DRM DisplayPort helpers, AUX bus, bridge, EDID, panel, mode, and probe-helper APIs.
- Linux regmap, platform, OF graph/IRQ, PHY, NVMEM, clocks through PHY/runtime PM, timers, spinlocks, mutexes, and ARM SMCCC secure calls.
- HDMI codec and ALSA IEC958 definitions for DP audio.
- Register and bit definitions from `mtk_dp_reg.h`.

## Integration Points

- Full DP exposes bridge detect, EDID, HPD, atomic bus-format negotiation, and audio codec support to the DRM/KMS stack.
- eDP uses AUX bus population and a downstream panel/bridge, avoiding runtime HPD IRQ handling.
- The driver registers a child `mediatek-dp-phy` platform device and passes the DP regmap to it.
- Secure monitor calls are used when muting/unmuting video, with per-port command bits supplied by match data.
- `mtk_drm_drv.c` integrates DP interface components separately through DP INTF/DPI-style display paths, while this file registers the actual DP transmitter driver as `mediatek-drm-dp`.

## Risks

- Link training has many stateful interactions with DPCD, PHY, HPD, and hardware patterns; retry/downscale errors can leave stale pattern or voltage settings if an exit path is missed.
- AUX transfer timeout handling returns NACK reply bits and may report either timeout or EIO depending on PHY state, so callers need to inspect both errno and reply.
- Audio plugged status is shared between bridge and codec paths and depends on correct locking around `plugged_cb` and `codec_dev`.
- eDP and full DP take different power/HPD paths, increasing regression risk when changing common init or suspend/resume code.
- The visible source snapshot contains apparent build defects, including a truncated `mt8188_dp_efuse_fmt` initializer in the displayed file, duplicate calls/lines in several functions, and use of `kmalloc_obj(*output_fmts)`, which should be validated by compilation.

## Test/Build Signals

- A clean build is the first signal because this large source has several visible syntax and helper-use hazards in the snapshot.
- AUX tests should cover native read/write, I2C read/write, zero-length transactions, payload splitting over `DP_AUX_MAX_PAYLOAD_BYTES`, timeout, and unplug behavior.
- Link tests should cover 1, 2, and 4 lanes, link-rate fallback, TPS2/TPS3/TPS4 capability selection, eDP fixed-panel training, and unplug during training.
- Bridge tests should cover EDID reads, sink-count detect, RGB versus YUV422 bus-format negotiation, bandwidth rejection in `mode_valid`, audio enable/mute, and suspend/resume.
