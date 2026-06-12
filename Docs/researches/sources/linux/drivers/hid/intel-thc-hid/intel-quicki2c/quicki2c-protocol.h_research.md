# Research: sources/linux/drivers/hid/intel-thc-hid/intel-quicki2c/quicki2c-protocol.h

## Purpose
Declares QuickI2C HIDI2C protocol operations used by PCI setup and HID low-level callbacks.

## Important APIs/data structures
Forward-declares `struct quicki2c_device` and declares power, GET/SET report, output report, device descriptor, report descriptor, and reset functions. Uses `enum hidi2c_power_state` from Linux HID-over-I2C headers.

## Control flow
The prototypes represent the protocol sequence used by probe: read device descriptor, allocate buffers, configure DMA, power on, reset, read report descriptor, then service HID raw requests.

## Dependencies
Includes `<linux/hid-over-i2c.h>` for protocol enums and constants.

## Integration points
Included by QuickI2C PCI and HID files to call protocol implementation.

## Risks
The `quicki2c_get_report()`/`set_report()` signatures take caller-provided buffers and lengths; implementation must enforce bounds using `report_buf`/`input_buf` sizes.

## Test/build signals
Build catches signature drift. Runtime protocol tests validate each declared operation through probe and HID feature/input/output report paths.
