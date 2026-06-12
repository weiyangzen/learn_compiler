# Research: sources/linux/drivers/media/rc/redrat3.c

## Purpose
This USB driver supports RedRat3 IR transceivers. It receives RedRat's packetized IR format, converts it to rc-core raw events, transmits raw IR by encoding rc-core pulse/space buffers into RedRat signal packets, controls carrier reporting/learning mode, and exposes an LED feedback device.

## Important APIs/data structures
`struct redrat3_header`, `struct redrat3_irdata`, and `struct redrat3_error` model the device protocol. `struct redrat3_dev` owns the `rc_dev`, USB device and endpoints, narrow/wide receive URBs, control URBs for learning and LED flash, DMA buffer, current receive packet, transmit state, carrier, and identity strings.

Key functions include `redrat3_process_ir_data`, `redrat3_send_cmd`, `redrat3_enable_detector`, `redrat3_get_timeout`, `redrat3_set_timeout`, `redrat3_reset`, packet accumulation helpers, `redrat3_handle_async`, `redrat3_transmit_ir`, `redrat3_wideband_receiver`, `redrat3_init_rc_dev`, probe/disconnect, and suspend/resume.

## Control flow
Probe finds narrow bulk-in, wide bulk-in, and bulk-out endpoints; allocates URBs and a coherent input buffer; resets and configures firmware parameters; registers LED feedback; registers an `RC_DRIVER_IR_RAW` device; then enables the detector and submits receive URBs. USB completions accumulate RedRat packets until the declared packet length is available. Signal packets are decoded by indexing into the `lens[]` table, alternating pulse and space events, appending a trailing timeout, and waking raw decoders.

Transmit flow rejects concurrent sends, converts each duration into a RedRat length, deduplicates lengths into the `lens[]` table, fills `sigdata[]`, bulk-writes the packet, and sends a vendor command to transmit it.

## Dependencies
The driver depends on USB core, coherent DMA buffers, control and bulk URBs, rc-core raw events, LED class devices, unaligned big-endian helpers, and module parameters for RedRat firmware tuning.

## Integration points
It integrates with rc-core through raw receive, raw transmit, timeout setter, TX carrier setter, and `s_carrier_report` for wideband/learning behavior. It integrates with userspace through rc input/LIRC surfaces and through LED feedback using the `rc-feedback` trigger.

## Risks
The narrow and wide URBs share `bulk_in_buf` and DMA address, so concurrent completions require careful device behavior assumptions. Packet accumulation is length-sensitive and resets on malformed sizes. Transmit uses `rr3->transmitting` as a simple boolean without an explicit lock. Module parameters are constrained by comments but not fully range-validated in the visible code.

## Test/build signals
The USB ID table covers original RedRat3 and RedRat3-II products, and `module_usb_driver` supplies module registration. Tests should cover endpoint discovery, firmware parameter setup, receive on narrow and wide paths, carrier reports, timeout get/set, transmit length-table overflow, LED flash URB completion, suspend/resume URB resubmission, and disconnect cleanup.
