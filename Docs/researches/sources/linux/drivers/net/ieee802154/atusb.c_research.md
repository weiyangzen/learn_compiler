# Research: sources/linux/drivers/net/ieee802154/atusb.c

## Purpose

`atusb.c` is a USB mac802154 driver for ATUSB-compatible IEEE 802.15.4 dongles and related firmware variants. It communicates with firmware through vendor USB control requests and bulk URBs, configures the embedded AT86RF transceiver, handles asynchronous TX completion and RX delivery, and registers a mac802154 hardware device.

## Important APIs/Data Structures

- `struct atusb` stores the `ieee802154_hw`, USB device, chip data, shutdown/error flags, delayed URB allocation work, idle/RX URB anchors, TX control request and URB, active TX SKB, ACK sequence, and firmware version/hardware type fields.
- `struct atusb_chip_data` selects channel-switch timing, RSSI base, and chip-specific channel/TX-power callbacks for ATUSB/RZUSB versus HULUSB.
- `atusb_ops` implements asynchronous transmit, energy detect, channel setup, start/stop, address filtering, TX power, LBT, CCA, CSMA, retries, and promiscuous mode.
- USB helpers use `usb_control_msg_send()`, `usb_control_msg_recv()`, `usb_fill_bulk_urb()`, `usb_submit_urb()`, anchors, and delayed work.
- The driver reuses AT86RF register/state/TRAC definitions from `at86rf230.h` and firmware request codes from `atusb.h`.

## Control Flow

- Probe allocates `ieee802154_hw`, initializes URB anchors and delayed work, preallocates RX URBs, allocates a TX URB, resets the RF chip through firmware, reads/configures chip identity and firmware revision/build strings, assigns an extended address from EEPROM or randomly, enables frame-retry support for newer firmware, registers the hardware, forces TRX off, and enables radio IRQ reporting through firmware.
- Start schedules delayed work to submit RX URBs and sends `ATUSB_RX_MODE` on. Stop kills idle URBs, sends `ATUSB_RX_MODE` off, and clears stored errors.
- RX URB work pulls idle URBs, allocates an SKB if needed, fills a bulk receive URB on endpoint 1, submits it, and retries later if allocation/submission fails.
- Incoming bulk URBs are parsed by `atusb_in_good()`. One- or two-byte messages are TX acknowledgments/TRAC status; longer messages are received frames with PHR, PSDU, CRC/LQI framing. Valid RX frames are trimmed and delivered via `ieee802154_rx_irqsafe()`.
- Transmit stores the SKB, increments an ACK sequence, fills a USB control URB for `ATUSB_TX`, and submits it. Completion of the actual radio transmit is reported later by an inbound firmware message and resolved by `atusb_tx_done()`.
- Channel, address filter, CSMA, retry, CCA, TX power, and promiscuous settings are translated into firmware-mediated register reads/writes.
- Disconnect marks shutdown, cancels delayed work, kills RX/TX URBs, unregisters hardware, frees the `ieee802154_hw`, and clears interface data.

## Dependencies

- USB core APIs, URBs, anchors, control/bulk pipes, delayed work, SKBs, and module infrastructure.
- mac802154/cfg802154 APIs and IEEE 802.15.4 PHY capability structures.
- `atusb.h` for vendor request ids, vendor/product ids, request direction flags, firmware hardware types, and build-size constants.
- `at86rf230.h` for embedded transceiver register, state, subregister, and TRAC definitions.

## Integration Points

- The driver registers as a `usb_driver` named `atusb` and matches the Qi Hardware vendor/product id with vendor-specific interface class.
- Firmware is a required protocol peer: it performs RF register access, TX, RX mode control, EEPROM EUI-64 reads, and build/revision reporting.
- mac802154 interacts only through `ieee802154_hw` and `atusb_ops`; the driver hides USB control/bulk details behind those callbacks.
- HULUSB support selects AT86RF212-specific channel, TX power, CCA ED, and LBT behavior through chip data.

## Risks

- TX completion is decoupled from control URB completion. The driver depends on firmware returning the matching ACK sequence; mismatches are treated as hardware transmit errors.
- RX SKB ownership moves to mac802154 when a valid frame is delivered. The code clears `urb->context` to avoid freeing a consumed SKB; ownership mistakes would double-free or leak SKBs.
- Firmware capability differences matter. Older firmware lacks EUI-64 reads and frame retries, so probe and feature flags must remain version-aware.
- USB disconnect can race delayed work and URB callbacks; the `shutdown` flag, work cancellation, and URB killing order are the main safeguards.
- Many configuration writes are vendor control messages with accumulated error tracking through `atusb->err`; missed error checks can make setup appear successful after a failed register write.

## Test/Build Signals

- Build signal: enabling `CONFIG_IEEE802154_ATUSB` with USB and mac802154 support should compile and register the USB id table.
- Probe signal: firmware revision/build, hardware type, transceiver identity, and permanent or random extended address should be logged before hardware registration succeeds.
- RX signal: starting the interface should submit RX URBs, and valid bulk frame messages should reach `ieee802154_rx_irqsafe()` with LQI.
- TX signal: `xmit_async` should submit a control URB and later complete/error the SKB when an inbound ACK/TRAC message with the expected sequence arrives.
- Disconnect signal: removing the USB dongle should cancel work, kill URBs, unregister hardware, and free allocations without callbacks using freed state.
