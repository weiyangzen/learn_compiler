# Research: sources/linux/drivers/hid/intel-thc-hid/intel-quickspi/quickspi-protocol.h

## Purpose
Declares QuickSPI HIDSPI protocol operations and the common acknowledgment wait timeout.

## Important APIs/data structures
Defines `QUICKSPI_ACK_WAIT_TIMEOUT` and declares input-data handling, GET/SET report, report descriptor retrieval, power control, and touch-device reset functions. Uses `enum hidspi_power_state` from Linux HID-over-SPI.

## Control flow
The prototypes expose the sequence used by probe and HID callbacks: reset TIC, get report descriptor, handle incoming data, set power, and perform raw GET/SET reports.

## Dependencies
Includes `<linux/hid-over-spi.h>` and forward-declares `struct quickspi_device`.

## Integration points
Included by QuickSPI device, PCI, HID, and protocol implementation files.

## Risks
`quickspi_get_report()` lacks a buffer length parameter, placing size responsibility on the caller and implementation state. The timeout constant is shared for reset, descriptor, and report waits even though those operations may have different timing needs.

## Test/build signals
Build catches signature drift. Runtime tests should exercise reset, descriptor retrieval, power transitions, and HID GET/SET report requests.
