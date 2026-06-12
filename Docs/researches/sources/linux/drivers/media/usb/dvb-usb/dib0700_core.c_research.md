# Research: sources/linux/drivers/media/usb/dvb-usb/dib0700_core.c

## Purpose

`dib0700_core.c` implements the core USB bridge driver logic for DiBcom DiB0700-based DVB USB devices. It provides bridge control helpers, firmware download, cold/warm identification, I2C master support for old and new firmware APIs, GPIO and clock control, transport-stream streaming control, remote-control setup and decoding, USB probe/disconnect, and module registration.

Device-specific properties and USB IDs are external; this file supplies the shared mechanics used by those device descriptions.

## Important APIs And Data Structures

The exported bridge helpers include `dib0700_get_version()`, `dib0700_ctrl_rd()`, `dib0700_set_gpio()`, `dib0700_set_i2c_speed()`, `dib0700_ctrl_clock()`, `dib0700_download_firmware()`, `dib0700_streaming_ctrl()`, `dib0700_change_protocol()`, `dib0700_rc_setup()`, and `dib0700_identify_state()`.

`dib0700_ctrl_wr()` is the local write-side control helper. It sends a vendor OUT control transfer where `tx[0]` is the request code and the full buffer is the payload. `dib0700_ctrl_rd()` performs vendor IN control transfers and encodes up to three request data bytes into USB control `value` and `index`.

`dib0700_i2c_algo` exposes `dib0700_i2c_xfer()`. That dispatcher selects `dib0700_i2c_xfer_new()` when `st->fw_use_new_i2c_api` is set and otherwise uses `dib0700_i2c_xfer_legacy()`.

`struct dib0700_rc_response` models the six-byte bulk remote-control message used by firmware 1.20 and newer. The completion handler decodes NEC, NECX, NEC32, or RC5-style data and reports events through the RC core.

Module parameters are `debug`, `nb_packet_buffer_size`, and the DVB adapter-number option. `nb_packet_buffer_size` controls USB transport-stream buffer sizing and is copied into bridge state during probe.

## Control Flow

Cold/warm identification allocates a small buffer and attempts `REQUEST_GET_VERSION`; a nonpositive response marks the device cold. Firmware download parses Intel HEX records with `dvb_usb_get_hexline()`, writes records over bulk endpoint 0x01, jumps to RAM address `0x70000000`, waits for firmware startup, reads firmware version, and adjusts stream buffer sizes for all registered DiB0700 device properties.

Probe iterates over the externally supplied `dib0700_devices[]` array and calls `dvb_usb_device_init()` until one succeeds. It then reads firmware version fields, stores `fw_version` and packet-buffer size in private state, chooses bulk remote-control mode for firmware 1.20 or newer, starts remote-control URB setup when applicable, and returns success.

I2C transfers lock the I2C mutex. The new API sends each message as an independent vendor read or write with start/stop flags, frontend bus selection, and master-I2C mode encoded into request fields. The legacy API holds both I2C and USB mutexes, packs address and payload into `st->buf`, handles write-then-read pairs with `REQUEST_I2C_READ`, and uses `REQUEST_I2C_WRITE` otherwise.

Streaming control optionally programs the USB transfer length for firmware 1.20.1 or newer, builds a `REQUEST_ENABLE_VIDEO` command, updates the bridge `channel_state` bit for the selected adapter or endpoint-derived adapter number, and writes the command under the USB mutex.

Remote-control setup is skipped for old firmware or missing interfaces. For newer firmware it allocates one URB and a six-byte buffer, selects endpoint 1 as either bulk IN or interrupt IN depending on the interface descriptor, submits the URB, and continuously resubmits it from `dib0700_rc_urb_completion()`.

Disconnect unregisters tuner and demodulator I2C clients stored in `dib0700_state`, drops module references, and exits the DVB USB device.

## Dependencies

The file depends on `dib0700.h` for request constants, state layout, debug macros, exported table declarations, and helper prototypes. It uses Linux USB control and bulk URB APIs, firmware parsing from the DVB USB core, I2C core, RC core, DVB USB device initialization/exit, module parameters, and the external DiB0700 device property and USB ID tables.

Firmware support depends on `dvb-usb-dib0700-1.20.fw`, declared with `MODULE_FIRMWARE()`. Newer functionality is gated by firmware versions such as `0x10200` and `0x10201`.

## Integration Points

The USB subsystem enters through `dib0700_driver` registered by `module_usb_driver()`. DVB USB integration is through `dvb_usb_device_init()`, externally supplied `dvb_usb_device_properties`, the exported I2C algorithm, streaming callbacks, firmware download callback, and adapter numbering.

Remote-control integration uses `rc_keydown()`, `rc_repeat()`, `d->props.rc.core.protocol`, and `dib0700_change_protocol()` to align firmware RC mode with the selected RC protocol.

Firmware download mutates stream buffer sizes in the external `dib0700_devices[]` table before DVB USB allocates URB buffers, making the module parameter and firmware version part of later streaming behavior.

## Risks

The shared `st->buf` is reused by version, GPIO, I2C, streaming, and RC setup paths. Correct mutex use is critical; new paths must avoid concurrent access without `usb_mutex` and/or `i2c_mutex` as appropriate.

The new I2C read path performs the USB read before checking whether `msg[i].len` exceeds `sizeof(st->buf)`. That means callers should not submit oversized reads, and future hardening should preserve behavior while avoiding buffer overflow risk.

Firmware-version thresholds control protocol selection. If firmware reports unexpected versions, the driver may use legacy I2C, skip bulk RC, or fail to set USB transfer length.

Remote-control URB completion frees the URB on errors or missing `rc_dev`, but otherwise resubmits without checking the return value from `usb_submit_urb()`. Persistent endpoint failure could silently stop RC input after a failed resubmit.

Firmware download changes every device property's stream buffer size globally. That is intentional for this driver model, but it couples one device's firmware/version handling to shared property tables.

## Test And Build Signals

Build signals include successful linkage with the external DiB0700 device table and USB ID table, exported `dib0700_i2c_algo`, and all helper prototypes declared in `dib0700.h`. The module should advertise firmware `dvb-usb-dib0700-1.20.fw`.

Runtime signals include a successful `REQUEST_GET_VERSION`, correct cold/warm detection, firmware download and jump-to-RAM success for cold devices, I2C transfers through either legacy or new API, successful GPIO and clock commands, streaming start/stop with expected channel-state bits, and RC events decoded from six-byte firmware 1.20 messages.
