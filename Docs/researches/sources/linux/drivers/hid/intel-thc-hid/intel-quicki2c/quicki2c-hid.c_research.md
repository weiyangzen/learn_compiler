# Research: sources/linux/drivers/hid/intel-thc-hid/intel-quicki2c/quicki2c-hid.c

## Purpose
Adapts QuickI2C devices to the Linux HID core by providing a HID low-level driver, raw report operations, output report support, device registration/removal, and input report injection.

## Important APIs/data structures
Defines `quicki2c_hid_ll_driver` callbacks: parse, start, stop, open, close, power, raw_request, and output_report. Exports `quicki2c_hid_probe()`, `quicki2c_hid_remove()`, and `quicki2c_hid_send_report()`. Uses `struct hid_device` and shared `struct quicki2c_device`.

## Control flow
Probe allocates a HID device, fills bus/parent/version/vendor/product/name/phys, associates `qcdev`, and calls `hid_add_device()`. Parse feeds the stored report descriptor to HID core. Raw requests resume runtime PM, dispatch GET/SET report to protocol helpers, then autosuspend. Input reports from the PCI IRQ path enter HID core through `hid_input_report()`.

## Dependencies
Depends on Linux HID/input/PM runtime APIs plus local QuickI2C device and protocol headers.

## Integration points
Called by `pci-quicki2c.c` after descriptor retrieval. Protocol helpers implement actual HIDI2C transactions. HID core calls these low-level operations after device registration.

## Risks
Start/open/close/power callbacks are no-ops, so power and readiness are handled entirely by PCI/protocol paths. Unsupported raw request types log but return the default `0`, which may look like success. Remove assumes `hid_dev` is valid.

## Test/build signals
Build validates HID low-level callback signatures. Runtime signals include `hid_add_device()` success, HID report parsing, GET/SET report behavior, output report delivery, and input events reaching userspace.
