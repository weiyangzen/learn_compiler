# Research: sources/linux/drivers/gpu/drm/bridge/sii902x.c

## Purpose
Implements the Silicon Image SII902x RGB-to-HDMI bridge driver. It handles HDMI/DVI output setup, mode programming, AVI and audio infoframes, EDID access through an I2C DDC bypass mux, HPD detection/notification, optional connector creation, and optional HDMI codec registration for I2S audio.

## Important APIs/data structures
`struct sii902x` contains the I2C client, regmap, DRM bridge, optional connector, reset GPIO, I2C mux, input bus width, a mutex protecting multi-register command sequences, and nested audio state. Key DRM callbacks are `sii902x_bridge_attach()`, `sii902x_bridge_mode_set()`, `sii902x_bridge_atomic_enable()`, `sii902x_bridge_atomic_disable()`, `sii902x_bridge_detect()`, `sii902x_bridge_edid_read()`, `sii902x_bridge_atomic_get_input_bus_fmts()`, `sii902x_bridge_atomic_check()`, and `sii902x_bridge_mode_valid()`. Audio integration is driven by `sii902x_audio_codec_ops`, and DDC pass-through by `sii902x_i2c_bypass_select()` / `sii902x_i2c_bypass_deselect()`.

## Control flow
`sii902x_probe()` verifies SMBus byte-data support, allocates state, initializes regmap and reset GPIO, reads the RGB input bus width from graph port 0, optionally finds a downstream bridge on port 1, enables supplies, and calls `sii902x_init()`. Initialization resets the chip, enables TPI mode, checks chip ID, clears/enables HPD interrupts, registers the HDMI audio codec when DT sound properties exist, creates an I2C mux for EDID, configures bridge metadata, and adds the DRM bridge. Mode setting writes TPI video timing bytes and packs an AVI infoframe. Atomic enable selects HDMI versus DVI based on connector display info and powers the output; disable powers it down. EDID reads select the I2C bypass mux and read over DDC while the driver mutex keeps audio/video register sequences atomic.

## Dependencies
Depends on I2C/SMBus, `i2c-mux`, regmap, GPIO descriptors, regulators, optional MCLK, OF graph helpers, media bus formats, DRM connector/bridge/EDID helpers, HDMI infoframe helpers, and `sound/hdmi-codec.h`. HPD notification uses DRM probe helper functions and bridge HPD notification.

## Integration points
The driver supports both legacy connector-owning attachment and bridge-chain attachment with `DRM_BRIDGE_ATTACH_NO_CONNECTOR`. It exposes `DRM_BRIDGE_OP_DETECT`, `DRM_BRIDGE_OP_EDID`, and optionally `DRM_BRIDGE_OP_HPD`. The I2C mux gates downstream DDC access through SII902x system-control bits. Audio appears as a platform HDMI codec device when `#sound-dai-cells` is present, with DAI ID mapped to graph port 3.

## Risks
Register access has two locking regimes: most paths use regmap under `sii902x->mutex`, while mux select/deselect must use unlocked raw SMBus while the adapter lock is held. Mixing those incorrectly can deadlock or corrupt `SII902X_SYS_CTRL_DATA` bits. DDC acquisition/release has timeouts and retry handling because the bus can stall. Audio MCLK is prepared in `hw_params()` before checking optional-clock absence, so optional clock behavior needs care. The checked-in source shows duplicate declarations/statements in several functions, which are build-risk signals in this file. `sii902x_bridge_atomic_get_input_bus_fmts()` returns `NULL` after allocating memory for unsupported bus widths, which is a small leak risk on invalid DT data.

## Test/build signals
Build signals cover DRM bridge/connector helpers, HDMI codec support, I2C mux APIs, and regmap. Runtime validation should show valid chip ID `0xb0`, stable HPD interrupts or polling, EDID reads through the mux, correct bus-format negotiation for 16/18/24-bit RGB, mode rejection outside 25-165 MHz, successful AVI infoframe programming, and working I2S audio setup/shutdown when sound DT bindings are present.
