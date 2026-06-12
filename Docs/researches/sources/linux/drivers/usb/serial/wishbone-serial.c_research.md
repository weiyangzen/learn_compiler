# Research: sources/linux/drivers/usb/serial/wishbone-serial.c

## Purpose
This file implements a compact USB serial driver for GSI Wishbone-Serial adapters. Its only device-specific behavior is notifying the Etherbone/Wishbone side when a byte stream opens or closes, so negotiation and bus cycle state are synchronized with the TTY lifecycle.

## Important APIs/Data Structures
The driver has a single USB ID entry matching vendor/product `0x1D50:0x6062` with vendor-specific interface class/subclass/protocol values. `GSI_VENDOR_OPENCLOSE` is the vendor request used by `usb_gsi_openclose()`.

The main driver object is `wishbone_serial_device`, a `usb_serial_driver` with one port and custom `open` and `close` callbacks. Data movement otherwise uses the USB serial generic implementation.

## Control Flow
`wishbone_serial_open()` first sends a vendor control message with value `1` to mark the device stream as open. If that succeeds, it calls `usb_serial_generic_open()`. If generic open fails, it sends the close notification to undo the device-side state.

`wishbone_serial_close()` performs the reverse order: it closes generic serial I/O first and then sends the vendor control message with value `0`. `usb_gsi_openclose()` targets endpoint zero, uses the current interface number as `wIndex`, has no data stage, and uses a 5 second timeout.

## Dependencies
The file depends on the USB serial core, USB control message helpers, TTY structures, and module registration through `module_usb_serial_driver()`. No project-local headers are used.

## Integration Points
The integration surface is the USB serial driver table. The vendor request integrates with firmware or gateware that expects explicit stream boundary notifications before and after generic serial bulk traffic. The request is scoped to the current alternate setting interface number.

## Risks
Open fails entirely if the vendor control message fails. Close ignores errors from the close notification, so device-side cleanup failures are only implicit. The implementation assumes the generic serial open/close path is otherwise sufficient for endpoint management and that the interface number is the correct control target.

## Test/Build Signals
Build signals are module compilation and modalias generation for the ID table. Runtime signals are successful TTY open, matching vendor control transfers on open and close, data transfer through generic USB serial paths, and recovery when generic open fails after the open notification.
