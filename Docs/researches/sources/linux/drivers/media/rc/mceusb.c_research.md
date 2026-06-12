# Research: sources/linux/drivers/media/rc/mceusb.c

## Purpose
Drives USB Microsoft Media Center/eHome compatible IR transceivers. It discovers many USB IDs, registers a raw IR rc-core device, receives MCE packetized IR samples, and optionally transmits IR through device TX ports.

## Important APIs/Data Structures
- `mceusb_dev_table` and `mceusb_model[]` describe supported USB IDs, endpoint quirks, generation flags, default maps, TX support, and second-receiver support.
- `struct mceusb_dev` stores USB endpoints, URBs, DMA buffer, parser state, command state, carrier/timeout/TX metadata, workqueue error flags, and the `rc_dev`.
- `mceusb_tx_ir()` converts rc-core pulse/space durations into 50 us MCE packet symbols with headers and trailers.
- `mceusb_set_tx_mask()`, `mceusb_set_tx_carrier()`, `mceusb_set_timeout()`, `mceusb_set_rx_wideband()`, and `mceusb_set_rx_carrier_report()` implement rc-core callbacks.
- `mceusb_process_ir_data()` parses USB receive buffers into command responses or raw `ir_raw_event` pulse/space samples.
- `mceusb_dev_recv()` is the inbound URB completion callback and resubmits the receive URB after successful processing.
- `mceusb_deferred_kevent()` recovers RX/TX endpoint halts from process context.

## Control Flow
- USB probe filters non-IR interfaces, finds bulk or interrupt IN/OUT endpoints, allocates the device state, coherent RX buffer, inbound URB, and rc-core device.
- The rc device is registered as `RC_DRIVER_IR_RAW`, receives protocol decoder allowance for all raw decoders, and defaults to an MCE/Hauppauge/Pinnacle map depending on model/vendor.
- Probe submits the inbound URB, queries emulator version and capabilities, performs generation-specific initialization, queries parameters, flashes LEDs on newer firmware, and enables wakeup.
- Inbound URBs feed the packet parser; IR data symbols are converted to raw events and flushed to rc-core when an event batch is complete.
- Transmit first selects TX ports, packetizes durations with 50 us granularity and `MCE_MAX_PULSE_LENGTH` chunking, then writes one or more USB packets synchronously.
- Disconnect unregisters the rc device, kills/free URBs and coherent buffers, cancels deferred work, and frees private state.
- Suspend kills the inbound URB; resume resubmits it.

## Dependencies
- USB core for device IDs, endpoint discovery, URBs, coherent DMA buffers, control messages, halt recovery, reset queuing, and PM callbacks.
- rc-core raw IR APIs for registration, raw-event storage, timeout handling, TX callbacks, and default keymaps.
- Linux workqueue, completion, bitops, slab, device wakeup, and input ID helpers.

## Integration Points
- The driver provides the raw receiver and transmitter behind the `mceusb` USB driver and is consumed by rc-core decoders and LIRC.
- Default keymap selection integrates with the keymap modules in this batch, especially `RC_MAP_RC6_MCE` and `RC_MAP_PINNACLE_PCTV_HD`.
- Wideband and carrier-report callbacks surface learning-receiver features through LIRC ioctls.
- The wakeup flag allows system wake through USB remote hardware when the platform supports it.

## Risks
- The USB ID/model table is large and quirk-heavy; endpoint assumptions or wrong flags can break specific receivers.
- Parser state crosses URB boundaries for IR data but intentionally rejects split command responses; changes can lose samples or mishandle command replies.
- TX timing is quantized to 50 us and long pulses/spaces are split; off-by-one packet length fixes can corrupt transmissions.
- URB completion runs in atomic context, while halt recovery is deferred; lifetime and reset-pending handling must remain race-safe.

## Test/Build Signals
- Build coverage requires `CONFIG_IR_MCEUSB` with USB and rc-core enabled.
- Runtime validation should include probe/disconnect, receive decoding, LIRC mode2 reads, carrier-report toggling on learning receivers, TX mask/carrier selection, suspend/resume, and endpoint-halt recovery.
- Debug logs from command parsing and parameter queries are useful signals for hardware-specific regressions.
