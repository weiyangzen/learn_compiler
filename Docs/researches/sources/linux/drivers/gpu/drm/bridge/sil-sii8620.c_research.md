# Research: sources/linux/drivers/gpu/drm/bridge/sil-sii8620.c

## Purpose
Implements the Silicon Image SiI8620 HDMI/MHL bridge driver. It handles multi-page I2C register access, MHL1/MHL3/eCBUS discovery and mode switching, EDID fetch and upstream EDID priming, HPD control, video start/stop, packed-pixel decisions, MSC messaging, burst/eMSC transfers, extcon cable detection, remote-control input over MHL RCP, and DRM bridge mode validation/fixup.

## Important APIs/data structures
`struct sii8620` is the central context: it contains the DRM bridge, device, optional RC device, crystal clock, reset/interrupt GPIOs, regulators, mutex, error latch, mode/sink state, MHL status/devcap/xdevcap arrays, EDID pointer, gen2 write-burst state, extcon notifier/work, MSC transmit queue, and burst buffers. Important enums are `enum sii8620_mode`, `enum sii8620_sink_type`, and `enum sii8620_mt_state`. MSC queue entries use `struct sii8620_mt_msg`. Key routines include `sii8620_cable_in()`, `sii8620_disconnect()`, `sii8620_mhl_init()`, `sii8620_set_mode()`, `sii8620_irq_thread()`, `sii8620_start_video()`, `sii8620_fetch_edid()`, `sii8620_mode_valid()`, and `sii8620_probe()`.

## Control flow
Probe allocates state, initializes the lock and MSC queue, gets the `xtal` clock, requests the IRQ with `IRQ_NOAUTOEN`, gets reset GPIO and supplies, initializes optional extcon notification, adds the DRM bridge, and powers on immediately when no extcon exists. Cable-in enables supplies and clock, releases reset, reads chip identity, configures the crystal-dependent registers, calls `sii8620_disconnect()` to normalize state, programs CBUS drive settings, and enables IRQ. The threaded IRQ reads `REG_FAST_INTR_STAT`, dispatches discovery, write-burst, CoC, TDM, MSC, error, block, EDID, DDC, and SCDT handlers, then drains burst RX, advances the MSC queue, sends burst data, and disconnects on error. Discovery progresses through RGND, MHL established, devcap reads, sink identification, EDID fetch, feature exchange, HPD enable, and SCDT-driven video start.

## Dependencies
Depends on `sil-sii8620.h` for register definitions, DRM bridge/CRTC/EDID/encoder helpers, DRM MHL protocol definitions, I2C transfer APIs, extcon, GPIO descriptors, regulators, clocks, threaded IRQs, OF graph helpers, mutex/list/workqueue primitives, unaligned access helpers, and optional RC core. HDMI/MHL infoframes use DRM/HDMI helpers and local MHL3 packing code.

## Integration points
The DRM bridge exposes `.attach`, `.detach`, `.mode_valid`, and `.mode_fixup`. Attach registers an RC input device when RC core is enabled. Mode validation depends on current MHL generation and peer devcap packed-pixel support; mode fixup records whether packed pixel is required. Extcon integration follows graph port 1 to a connector/MUIC parent and switches between notifier-driven cable handling and always-on mode. The driver fetches downstream EDID over the SiI8620 DDC engine, writes it into the upstream EDID FIFO, and uses HPD override registers to signal availability to the upstream HDMI source.

## Risks
This file has many protocol state transitions under one mutex, with an error latch that can abort later I2C operations until cleared. Incorrect interrupt clearing or MSC queue state can leave the driver stuck busy or disconnect unexpectedly. EDID fetch allocates and resizes buffers based on extension count and must abort cleanly if CBUS disconnects mid-read. Packed-pixel decisions depend on devcap data that may not be available early. Extcon graph discovery assumes the remote connector hierarchy is present when using notifier mode. The checked-in source includes duplicated lines and duplicated pointer advancement in `sii8620_burst_rx_all()`, which are source-level build or behavioral risk signals.

## Test/build signals
Build signals include successful inclusion of the large register header, DRM MHL definitions, extcon, RC core conditionals, and I2C driver registration. Runtime validation requires hardware: power-on chip ID read, extcon cable-in/out handling, IRQ dispatch across discovery/MSC/DDC/SCDT paths, EDID fetch and upstream EDID priming, HPD transitions, MHL1 and MHL3 mode negotiation, eCBUS/feature-complete exchange, packed-pixel mode selection, RCP input events, and clean disconnect/remove paths.
