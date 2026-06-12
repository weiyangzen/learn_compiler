# Research: sources/linux/drivers/hid/intel-thc-hid/intel-quickspi/quickspi-hid.h

## Purpose
Declares the QuickSPI HID glue API used by PCI and protocol receive code.

## Important APIs/data structures
Forward-declares `struct quickspi_device` and declares `quickspi_hid_send_report()`, `quickspi_hid_probe()`, and `quickspi_hid_remove()`.

## Control flow
The API supports HID device registration/removal during probe/remove and input report forwarding during RXDMA processing.

## Dependencies
Has minimal direct dependencies; implementation relies on Linux HID APIs and shared QuickSPI device state.

## Integration points
Included by QuickSPI PCI, HID, and protocol files.

## Risks
Lifetime and synchronization are implicit. Callers must avoid sending reports before HID registration or after removal.

## Test/build signals
Build catches prototype mismatches. Runtime signals are successful HID registration and input report forwarding.
