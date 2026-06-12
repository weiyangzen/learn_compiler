# Research: sources/linux/drivers/gpu/drm/bridge/synopsys/dw-dp.c

## Purpose
`dw-dp.c` is a shared Synopsys DesignWare DisplayPort transmitter bridge library. It owns the DP AUX channel, HPD handling, link capability parsing, link training, video stream programming, and bridge callbacks used by platform-specific binders.

## Important APIs/Data Structures
- `struct dw_dp` embeds `drm_bridge`, `regmap`, PHY, clocks, reset, IRQ/completion/work state, `drm_dp_aux`, link state, platform data, and SDP register-bank allocation bitmap.
- `struct dw_dp_link` caches DPCD bytes, revision, rate, lanes, sink count, VSC SDP support, link capabilities, training state, and sink descriptor.
- `struct dw_dp_bridge_state` extends `drm_bridge_state` with adjusted mode, video mapping, output color format, bpc, and bpp.
- `dw_dp_output_formats[]` maps media bus formats to DP color formats and hardware video mappings.
- Exported `dw_dp_bind()` allocates, initializes, registers, and attaches the shared bridge for platform drivers.

## Control Flow
`dw_dp_bind()` allocates the bridge, ioremaps registers, creates a 32-bit MMIO regmap, obtains PHY/clocks/reset, configures bridge ops and connector type, registers a DP AUX adapter, attaches the bridge to the encoder, initializes HPD/AUX interrupts, initializes the PHY, and requests the IRQ. AUX transfers write or read up to 16 bytes through hardware data registers, issue `DW_DP_AUX_CMD`, wait on a completion signaled by the IRQ, and translate hardware reply state into DRM DP AUX replies.

Detection checks hardware HPD and then powers the PHY long enough to parse DPCD and sink count. EDID reads similarly power the PHY and use the AUX DDC adapter. Atomic check validates the selected output bus format, stores color/depth state, and fixes up horizontal timing constraints. Mode validation rejects 4:2:0-only modes without VSC SDP support and bandwidths that exceed the current lane/rate state. Atomic enable reserves SDP bank 0, powers up the link, trains it, and programs video timing/MSA/TU registers; disable stops video, powers down the link, clears SDP allocation, and resets the controller.

Link training starts from parsed capabilities and platform/PHY limits, configures PHY lanes/rate/SSC, writes DPCD link settings, runs clock recovery and channel equalization with DP training patterns, updates voltage/pre-emphasis requests, and downgrades link rate on failure when bandwidth permits. Fast training is attempted only after a previously valid train and when the sink advertises it. HPD IRQs distinguish short IRQs from long plug/unplug events; short IRQs can retrain the link while long events call DRM hotplug notification.

## Dependencies
The file depends on Linux regmap MMIO, PHY, clocks, reset, IRQ, completions, workqueues, mutexes, and bit operations. DRM dependencies include bridge atomic helpers, DP AUX/DPCD helpers, EDID helpers, display mode/color format helpers, and media bus formats.

## Integration Points
Platform drivers call `dw_dp_bind(dev, encoder, plat_data)` and provide maximum link rate and pixel mode through `struct dw_dp_plat_data`. The bridge exposes `DRM_BRIDGE_OP_DETECT`, `EDID`, and `HPD`, a DisplayPort connector type, and YCbCr 4:2:0 support. DP sinks interact through AUX for DPCD, EDID, link power, training pattern, and link status transactions. PHY drivers provide lane/rate/voltage configuration and bus-width/link-rate attributes.

## Risks
The driver relies on valid platform data, PHY attributes, and current link state during mode validation; before a sink is parsed, lane/rate state may be conservative or zero. AUX read handling only copies data for `DP_AUX_NATIVE_REPLY_ACK`, so I2C-over-AUX reply semantics need careful validation. Link downgrade stops at RBR or when downgraded bandwidth cannot carry the selected mode. Atomic timing fixups silently modify adjusted modes, which can surprise upstream components. HPD work and IRQ state are serialized only around `hotplug.long_hpd`; link retraining still depends on modeset locking and valid bridge device state.

## Test/Build Signals
Build signals come from `CONFIG_DRM_DW_DP` selecting DP/display/KMS helpers and regmap MMIO. Runtime validation should cover AUX EDID reads, DPCD parsing, HPD plug/unplug and short IRQ retrain, link training across lane/rate combinations, YCbCr 4:2:0 VSC SDP emission, and timing edge cases for hfront-porch, hsync, and hback-porch constraints.
