# Research: sources/linux/drivers/mfd/dln2.c

## Purpose
This file is the USB MFD core for the Diolan DLN-2 adapter. It manages USB bulk RX/TX, command/response matching, event callback dispatch, hotplug MFD child devices, suspend/resume, and disconnect-safe transfer cancellation for GPIO, I2C, SPI, and ADC functions.

## Important APIs/Data Structures
- `struct dln2_header` and `struct dln2_response` define the device protocol framing.
- `struct dln2_dev` holds USB endpoints, RX URBs, per-module response slots, event callback list, and disconnect state.
- `struct dln2_mod_rx_slots` and `struct dln2_rx_context` match in-flight commands to received URBs by module handle and echo slot.
- Exported APIs: `dln2_transfer()`, `dln2_register_event_cb()`, and `dln2_unregister_event_cb()`.
- `dln2_devs` describes child devices `dln2-gpio`, `dln2-i2c`, `dln2-spi`, and `dln2-adc`.

## Control Flow
USB probe accepts interface 0, discovers bulk endpoints, allocates state, initializes wait queues/spinlocks/completions, allocates and submits RX URBs, verifies hardware ID and serial number, then adds hotplug MFD children. Child transfers allocate a response slot, send a framed USB bulk command, wait for the matching RX completion, copy response payload, free the slot, and resubmit the held URB. RX URBs either dispatch asynchronous events through registered callbacks or complete a matching transfer. Disconnect and suspend mark the device disconnected, complete waiters, wait for active transfers, and kill RX URBs.

## Dependencies
- USB core, MFD core, platform devices, wait queues, completions, RCU lists, spinlocks, and DLN2 public MFD header.
- Child drivers consume platform data handles and call `dln2_transfer()`.

## Integration Points
- USB ID `0xa257:0x2013` binds the core.
- ACPI `_ADR` matching maps child functions.
- Event callbacks allow child drivers to receive asynchronous module events by command ID.

## Risks
- Command matching depends on echo slot reuse and URB resubmission discipline; late responses are warned and discarded.
- Event callback registration uses RCU plus a spinlock; callback lifetime must match child device lifetime.
- Disconnect races are mitigated by active transfer accounting, but missed wakeups would hang disconnect.

## Test/Build Signals
- Build signal is `module_usb_driver(dln2_driver)` and exported DLN2 symbols.
- Runtime probe should log the DLN2 serial and create four child devices.
- Transfer timeout, disconnect during transfer, suspend/resume, and event callback delivery are critical tests.
