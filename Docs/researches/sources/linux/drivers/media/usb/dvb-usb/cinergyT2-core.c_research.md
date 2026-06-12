# Research: sources/linux/drivers/media/usb/dvb-usb/cinergyT2-core.c

## Purpose
This file implements the DVB USB core driver for the TerraTec/qanu Cinergy T2 USB2 DVB-T receiver. It handles USB probing, power and streaming commands, frontend attachment, legacy remote polling/repeat handling, and DVB USB device property registration.

## Important APIs/data structures
- Module parameters: `debug` and `adapter_nr`.
- `struct cinergyt2_state` stores a remote-repeat counter and a 64-byte shared endpoint-1 command buffer.
- `cinergyt2_streaming_ctrl()` sends `CINERGYT2_EP1_CONTROL_STREAM_TRANSFER`.
- `cinergyt2_power_ctrl()` sends `CINERGYT2_EP1_SLEEP_MODE`.
- `cinergyt2_frontend_attach()` calls `cinergyt2_fe_attach()` and verifies communication by requesting firmware version.
- `rc_map_cinergyt2_table[]`, `repeatable_keys[]`, and `cinergyt2_rc_query()` implement legacy remote key mapping and repeat suppression.
- `cinergyt2_properties` defines one adapter, one frontend, bulk stream endpoint 0x02, endpoint-1 generic control, power control, remote polling, and the warm USB ID.

## Control flow
USB probe calls `dvb_usb_device_init()` with `cinergyt2_properties`. The DVB USB framework allocates `struct cinergyt2_state`, powers the device through `power_ctrl`, attaches the frontend, and uses endpoint 1 for generic control messages. Streaming starts/stops by writing a two-byte command buffer. Remote polling every 50 ms reads five bytes from `CINERGYT2_EP1_GET_RC_EVENTS`; `0xff` in byte 4 is treated as a repeat marker after `RC_REPEAT_DELAY`, while normal events are massaged into a NEC-compatible buffer for `dvb_usb_nec_rc_key_to_event()`.

## Dependencies
The file depends on `cinergyT2.h` for endpoint command IDs, debug macros, and `cinergyt2_fe_attach()`. It relies on the DVB USB core for probe/init/exit, generic read/write transfers, remote decoding helpers, and stream configuration types. It also uses Linux input key codes through the header.

## Integration points
It integrates with `cinergyT2-fe.c` through frontend attach, with USB core through `struct usb_driver`, with the DVB USB framework through `cinergyt2_properties`, and with legacy remote infrastructure through the key map and `rc_query`. The firmware-version query during frontend attach doubles as an early device communication check.

## Risks
- `cinergyt2_frontend_attach()` releases the frontend on firmware-version failure but does not explicitly clear the frontend pointer afterward.
- Remote repeat handling depends on `d->last_event` and a small repeatable-key allowlist.
- Endpoint command buffers are shared under `d->data_mutex`; all future command paths must preserve that locking.
- Only a warm ID is listed, implying firmware or boot handling is outside this driver path.

## Test/build signals
Build signals require `cinergyt2_fe_attach()` and DVB USB legacy remote helpers. Runtime signals include successful firmware-version request during attach, sleep/stream commands returning nonnegative status, remote key events matching `rc_map_cinergyt2_table`, and TS data on bulk endpoint 0x02 with five 512-byte buffers.
