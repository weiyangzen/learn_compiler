# Research: sources/linux/drivers/gpu/drm/bridge/ite-it6505.c

## Purpose

This file implements the ITE IT6505 DisplayPort transmitter DRM bridge. It manages power sequencing, Type-C/extcon attach state, DP AUX and EDID access, DPCD capability parsing, link training, video/audio packet setup, optional HDCP authentication, HPD/IRQ handling, runtime PM, and debugfs controls.

## Important APIs/Data Structures

- `struct it6505` is the central state object: it contains `drm_dp_aux`, `drm_bridge`, regmap, regulators/reset GPIO, extcon state, locks, link and mode state, DPCD cache, lane/rate configuration, HDCP work items, audio data, cached EDID, debugfs root, and IRQ number.
- `struct it6505_drm_dp_link` stores sink revision, rate, lane count, and enhanced-frame capability.
- `enum aux_cmd_type`, `enum aux_cmd_reply`, `enum link_train_status`, and `enum hdcp_state` describe AUX operations, replies, link state, and HDCP state.
- `it6505_bridge_funcs` exposes attach/detach, mode validation, atomic pre-enable/enable/disable/post-disable, detect, and EDID read.
- `it6505_aux_transfer()` implements the DRM DP AUX transfer callback, routing native AUX and I2C-over-AUX requests to the chip-specific FIFO/user-mode sequences.
- `it6505_int_threaded_handler()` dispatches HPD, HPD IRQ, SCDT/video, HDCP, AUX, audio FIFO, and link-training interrupts.

## Control Flow

- I2C probe allocates the bridge, initializes locks, obtains the extcon device, creates the banked regmap, gets regulators and reset GPIO, parses DT limits and lane-swap settings, requests a disabled threaded IRQ, initializes work items/completion/debugfs/runtime PM, initializes `drm_dp_aux`, sets bridge type/ops, and registers the bridge.
- Runtime power-on enables regulators in sequence, toggles reset, marks the chip powered, resets logic, unmasks interrupts, writes initial chip configuration, powers lanes off, and enables the IRQ. Power-off disables IRQ/reset/regulators and clears sink count.
- Attach requires `DRM_BRIDGE_ATTACH_NO_CONNECTOR`, registers the AUX channel with the DRM device, and starts extcon notifier handling. Extcon work powers the bridge on/off as the DP alternate-mode connection changes.
- Atomic pre-enable gets runtime PM. Atomic enable builds an AVI infoframe from the adjusted mode, adjusts pixel clock phase, mutes/resets video, writes the infoframe, enables interrupts, resets video, and powers up the DP link. Atomic disable powers down the DP link and mutes video. Atomic post-disable drops runtime PM.
- HPD high powers AUX, reads DPCD, initializes variable defaults, parses link capabilities, powers up the sink, records sink count, powers lanes, and resets video if needed. SCDT/video-stable interrupts schedule link training.
- Link training first tries hardware auto training with retry countdown; when exhausted and supported, it performs software step training through DP clock recovery and channel equalization helpers.
- EDID is read through custom AUX EDID FIFO transfers and cached until HPD/sink-count changes remove it.
- HDCP work reads BKSV, starts part 1 authentication, handles repeater KSV list checking with SHA-1, and reacts to CP IRQ or failure interrupts.

## Dependencies

- Uses Linux I2C, regmap, regulators, GPIO, extcon, runtime PM, IRQs, workqueues, completions, debugfs, SHA-1, and device properties.
- Uses DRM bridge, DP AUX/DPCD/link-training helpers, EDID helpers, HDMI AVI infoframe helpers, connector status, and display mode structures.
- Optional audio hooks use HDMI codec types and plugged callbacks when compiled in the surrounding kernel configuration.

## Integration Points

- Device tree supplies the I2C device, extcon phandle, reset GPIO, `pwr18` and `ovdd` regulators, optional `no-laneswap`, optional `afe-setting`, endpoint `data-lanes`, and input endpoint `link-frequencies`.
- Type-C polarity can drive lane swap through `EXTCON_PROP_USB_TYPEC_POLARITY` unless lane swap is disabled by DT.
- The bridge exposes DP connector semantics with detect, EDID, and HPD bridge ops; consumers interact with it through the DRM bridge chain and DP AUX channel.
- Debugfs creates `it6505-debugfs/receive_timing`, `force_power_on_off`, and `enable_drv_hold` for bring-up diagnostics.

## Risks

- The driver has many asynchronous paths: extcon work, threaded IRQs, link-training work, HDCP delayed work, and runtime PM must remain ordered around `powered`, AUX access, and cached EDID.
- AUX/native/I2C transactions are limited by hardware FIFO sizes and rely on retries, reply decoding, and HPD status; failures can propagate as EDID or DPCD read errors.
- Link training combines hardware auto-training and software step-training fallback; retry counters, sink-count zero behavior, and branch-device handling are subtle.
- HDCP state handling is internal and workqueue-based, with KSV validation and SHA-1 comparison paths that are sensitive to DPCD reads and repeater limits.
- DT parsing has fallback defaults for invalid lanes and link frequencies, which may mask board-description errors until mode validation or link training.

## Test/Build Signals

- Build signal is successful I2C driver registration for `ite,it6505`, DP AUX integration, runtime PM ops, and debugfs helpers.
- Probe signal includes extcon acquisition, regmap creation, regulator/reset setup, IRQ request, AUX initialization, and bridge registration.
- Runtime tests should cover extcon attach/detach power sequencing, HPD high/low and HPD IRQ handling, EDID caching/invalidation, mode rejection above `max_dpi_pixel_clock`, and DP AUX native/I2C transfers.
- Display validation should cover auto-training success, step-training fallback, lane counts from DT, lane swap polarity, video FIFO/SCDT resets, audio FIFO recovery, and suspend/resume power-off/on.
