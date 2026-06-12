# Research: sources/linux/drivers/gpu/drm/bridge/tda998x_drv.c

## Purpose

`tda998x_drv.c` is an I2C DRM bridge driver for NXP TDA998x/TDA1998x HDMI transmitters. It programs HDMI video timing, supports HPD and EDID through the chip's CEC/DDC-side registers, exposes bridge EDID/detect/HPD operations, can create a DRM connector when requested by the attach flags, registers an auxiliary TDA9950 CEC I2C device, and optionally exposes HDMI audio through the `hdmi-codec` platform device.

## Important APIs and Data Structures

- `struct tda998x_priv` contains HDMI and CEC I2C clients, paged-register mutex state, revision ID, bridge/connector objects, audio settings, EDID wait/timer/work state, CEC notifier/glue, and optional calibration GPIO.
- `struct tda998x_audio_route` and `struct tda998x_audio_settings` describe audio port routing, infoframe data, sample rate, channel status, and CTS/N setup.
- Register helpers `set_page()`, `reg_read_range()`, `reg_write_range()`, `reg_read()`, `reg_write()`, `reg_write16()`, `reg_set()`, and `reg_clear()` handle the chip's paged I2C register map.
- `tda998x_bridge_funcs` provides attach/detach, mode validation, mode set, enable/disable, EDID read, detect, and HPD enable/disable.
- `audio_codec_ops` implements HDMI codec callbacks for `hw_params`, shutdown, mute, and ELD retrieval.

## Control Flow

Probe validates I2C functionality, allocates the bridge state, initializes mutexes, waitqueues, timer, and hotplug work, derives the CEC address from the HDMI I2C address, wakes and resets the device, reads and validates the revision, enables DDC, configures interrupt state, optionally requests a threaded IRQ, registers a CEC notifier and a companion `tda9950` I2C device, enables EDID-read interrupts, parses `video-ports` and `audio-ports` properties, optionally registers an HDMI codec device, sets bridge ops/type/OF node, and adds the bridge.

HPD/EDID flow is split between `tda998x_irq_thread()`, a 100 ms EDID-delay timer after HPD assertion, hotplug work, and `read_edid_block()`. EDID reads either wait on the IRQ-driven EDID block-read event or poll the interrupt flag when no IRQ exists. Connector mode probing updates EDID, CEC physical address, ELD/audio capability, and mode list.

Mode setting computes HDMI timing generator register values from the DRM mode, handles interlace and double-clock repeat, selects TMDS serializer divisors, configures color range conversion when limited RGB is needed, sets input/output sync polarity, writes active/sync window registers, emits AVI/vendor infoframes when CEA support permits, and configures audio if the sink has audio. Bridge enable/disable gates the video ports and applies stored VIP mux settings.

## Dependencies

This driver depends on I2C, DRM bridge/connector helpers, DRM EDID/HDMI helpers, DRM probe helper, IRQ/timer/workqueue infrastructure, CEC notifier and TDA9950 glue, GPIO for optional CEC calibration, and the HDMI codec interface. It uses OF properties for video port muxing and audio port enable masks, but also supports I2C ID matching.

## Integration Points

As a DRM bridge it supports both bridge-managed connector-less operation and legacy connector creation depending on attach flags. HPD and EDID are exposed via `DRM_BRIDGE_OP_HPD`, `DRM_BRIDGE_OP_EDID`, and `DRM_BRIDGE_OP_DETECT`. Audio integration is through a registered `hdmi-codec` platform device that calls back into this driver. CEC integration is through a notifier plus a separately instantiated `tda9950` I2C client sharing IRQ and glue callbacks.

## Risks

The paged I2C register scheme requires serialized page selection, so missing mutex use would corrupt accesses; the helper paths consistently guard page changes. EDID near HPD assertion is known to be unreliable, so the timer delay is required and can affect mode-probe latency. Audio programming depends on TMDS clock from the current mode and sink audio capability, so audio may not configure until mode set and EDID state are coherent. IRQ and work cleanup must remain ordered to avoid hotplug work after remove. Mode limits differ by revision: TDA19988 allows 165 MHz, while others are limited to 150 MHz.

## Test and Build Signals

Build should cover DRM bridge, connector helpers, HDMI/EDID helpers, I2C, CEC notifier/TDA9950 glue, IRQ, GPIO, OF, and HDMI codec configurations. Runtime signals include recognized revision IDs, successful CEC companion device creation, stable HPD IRQ/polling behavior, EDID reads without timeouts, correct mode rejection above chip clock limits, HDMI output with correct sync/range behavior, and working I2S or SPDIF audio when `audio-ports` is configured and the sink advertises audio.
