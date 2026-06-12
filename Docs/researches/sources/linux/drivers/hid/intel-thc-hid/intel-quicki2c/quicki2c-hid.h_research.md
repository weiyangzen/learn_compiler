# Research: sources/linux/drivers/hid/intel-thc-hid/intel-quicki2c/quicki2c-hid.h

## Purpose
Declares the QuickI2C-to-HID integration API used by PCI and protocol code.

## Important APIs/data structures
Forward-declares `struct quicki2c_device` and declares `quicki2c_hid_send_report()`, `quicki2c_hid_probe()`, and `quicki2c_hid_remove()`.

## Control flow
The header defines the call surface: PCI code registers/removes the HID device, while receive paths forward input report payloads through `quicki2c_hid_send_report()`.

## Dependencies
Only depends on C declarations and `size_t` availability from includers; implementation includes HID headers.

## Integration points
Included by `pci-quicki2c.c`, `quicki2c-hid.c`, and `quicki2c-protocol.c`.

## Risks
Minimal API leaves lifetime guarantees implicit: callers must ensure `qcdev->hid_dev` exists before sending reports and is not destroyed during IRQ delivery.

## Test/build signals
Build catches prototype mismatches. Runtime success is reflected in HID registration and input report forwarding.
