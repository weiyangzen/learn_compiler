# Research: sources/linux/drivers/media/usb/go7007/go7007-usb.c

## Purpose
`go7007-usb.c` is the operational USB transport and board-binding driver for WIS GO7007 USB capture devices. It identifies supported boards, boots the encoder, configures I2C access, allocates stream URBs, bridges USB control/bulk transfers into GO7007 HPI operations, and registers the encoder with V4L2 and optional ALSA layers.

## Important APIs/Data Structures
- `struct go7007_usb_board` stores board-specific GO7007 metadata plus USB transport flags.
- `struct go7007_usb` stores the USB device, board pointer, interrupt/video/audio URBs, and EZ-USB I2C lock.
- Static board descriptors cover Matrix, Star Trek, XMen, Plextor, Lifeview, Endura, Adlink, Sensoray 2250, and ADS USBAV variants.
- `go7007_usb_id_table[]` maps USB IDs to `GO7007_BOARDID_*` driver info.
- `go7007_usb_ezusb_hpi_ops` and `go7007_usb_onboard_hpi_ops` implement the HPI abstraction declared in `go7007-priv.h`.
- USB callbacks include `go7007_usb_readinterrupt_complete()`, `go7007_usb_read_video_pipe_complete()`, and `go7007_usb_read_audio_pipe_complete()`.

## Control Flow
`go7007_usb_probe()` selects a board descriptor from `id->driver_info`, allocates `struct go7007` and USB context, assigns the correct HPI operations, allocates an interrupt URB, boots the encoder, optionally registers the EZ-USB I2C adapter, performs board disambiguation for reused XMen IDs, probes tuner straps for PX-TV402U, warns about full-speed USB on high-speed devices, allocates video and optional audio URBs, and calls `go7007_register_encoder()`. Streaming starts when the V4L2 layer calls the HPI `stream_start` operation, which submits video URBs and optional audio URBs. Video completions feed `go7007_parse_video_stream()`, audio completions call `go->audio_deliver`, and both resubmit while streaming. Disconnect removes ALSA when active, marks shutdown, disconnects V4L2, unregisters the video device, and releases the V4L2 device reference.

## Dependencies
- Linux USB core, control/bulk/interrupt URB APIs, USB device ID matching, and module USB driver registration.
- GO7007 core APIs declared in `go7007-priv.h`.
- V4L2 and media I2C support for subdevice probing and tuner setup.
- Board-specific companion drivers, including the Sensoray 2250 subdevice and external media I2C devices named by board descriptors.

## Integration Points
This file is the main bridge between hardware and the rest of the GO7007 stack. It supplies `go->hpi_ops` consumed by firmware, core, and I2C code. It allocates stream URBs that feed the parser in the core driver and the ALSA callback in `snd-go7007.c`. It registers either an EZ-USB I2C adapter or relies on the on-board adapter path, and it passes final device setup to `go7007_register_encoder()` so V4L2 and optional sound devices become visible.

## Risks
- Probe has many allocation and hardware-init stages; all failures funnel through release paths that must tolerate partially initialized URBs and adapters.
- Several board IDs are ambiguous and require heuristic probing or the `assume_endura` module parameter.
- USB1.1 operation is known to silently corrupt streams for EZ-USB boards even though the driver only logs a warning.
- Stream completion callbacks depend on exact transfer lengths; short reads stop processing and log errors.
- The audio URB failure cleanup loop after partial submit kills only indexes `0..6`, which may miss an already submitted URB depending on the failing index.

## Test/Build Signals
- Build checks should include USB, V4L2, I2C, tuner, and GO7007 core symbols.
- Probe success logs should identify the board and later report V4L2 registration.
- Runtime coverage should include firmware boot, stream start/stop, disconnect during streaming, optional audio capture, PX-TV402U tuner strap detection, and Sensoray 2250 initialization.
