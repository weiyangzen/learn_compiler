# Research: sources/linux/drivers/media/usb/dvb-usb/dibusb-common.c

## Purpose
This file provides common protocol, I2C, power, streaming, PID filter, EEPROM, and legacy remote-control helpers for DiBUSB-based receivers. The DiBUSB MB and MC drivers reuse these routines through exported symbols and property callbacks.

## Important APIs/Data Structures
- `dibusb_streaming_ctrl`, `dibusb_pid_filter`, and `dibusb_pid_filter_ctrl` forward stream and PID operations into `struct dibusb_state.ops` demod callbacks.
- `dibusb_power_ctrl` and `dibusb2_0_power_ctrl` issue DiBUSB firmware IOCTL requests for wake/sleep behavior.
- `dibusb2_0_streaming_ctrl` combines demod FIFO control with FX2 stream enable/disable requests.
- `dibusb_i2c_algo` implements `master_xfer` over bulk control request `DIBUSB_REQ_I2C_READ`/`DIBUSB_REQ_I2C_WRITE`.
- `dibusb_read_eeprom_byte` reads byte offsets from EEPROM address `0x50`.
- `rc_map_dibusb_table` and `dibusb_rc_query` support legacy NEC-style remote polling through `dvb_usb_nec_rc_key_to_event`.

## Control Flow
Common dvb-usb setup registers this file's I2C algorithm when the device properties point at `dibusb_i2c_algo`. I2C transfers are serialized by `d->i2c_mutex` and converted to DiBUSB bulk control messages. Feed start/stop in the DVB core calls the selected streaming and PID filter callbacks, which in turn call demod-specific operations captured during frontend attach. Remote polling sends `DIBUSB_REQ_POLL_REMOTE`, reads five bytes, and translates them through the common NEC helper.

## Dependencies
The file includes `dibusb.h`, which supplies request IDs, `struct dibusb_state`, exported prototypes, and `dvb-usb.h`. It depends on the common dvb-usb bulk helpers `dvb_usb_generic_rw` and `dvb_usb_generic_write`, Linux I2C core types, input key codes, and demod operation hooks populated by DiB3000 attach code.

## Integration Points
`dibusb-mb.c` and `dibusb-mc.c` reference these helpers from their `struct dvb_usb_device_properties`. `dibusb-mc-common.c` uses `dibusb_read_eeprom_byte` for tuner IF calibration. The common dvb-usb remote layer consumes `rc_map_dibusb_table` and `dibusb_rc_query` when a DiBUSB device advertises legacy remote support.

## Risks
The I2C wrapper caps transfers at `MAX_XFER_SIZE` and intentionally blocks unsafe raw reads from EEPROM address `0x50`. Changing that behavior can expose broken firmware I2C semantics. `legacy_dvb_usb_setkeycode` bugs outside this file can affect the exported keymap. The fixed remote map size used by drivers must stay aligned with `rc_map_dibusb_table`. Streaming control order matters: firmware streaming should not be enabled before the demod FIFO is ready.

## Test/Build Signals
Build should produce exported symbols consumed by DiBUSB modules. Runtime signals include successful I2C transfers to demod/tuner/EEPROM, firmware power wake commands on probe, stable stream start/stop, PID table updates under filtered feeds, and remote key events from DiBUSB remotes.
