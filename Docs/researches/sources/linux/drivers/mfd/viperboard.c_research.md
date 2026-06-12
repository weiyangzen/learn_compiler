# Research: sources/linux/drivers/mfd/viperboard.c

## Purpose
This file is the USB MFD core driver for the Nano River Technologies Viperboard. It identifies the USB device, stores shared USB state, queries firmware version bytes, and creates hotplug child devices for GPIO, I2C, and ADC functions.

## Important APIs/Data Structures
- `vprbrd_table[]` matches USB vendor/product `0x2058:0x1005`.
- `vprbrd_devs[]` declares MFD children named `viperboard-gpio`, `viperboard-i2c`, and `viperboard-adc`.
- `vprbrd_probe()` allocates and initializes `struct vprbrd`, queries version information through USB control messages, and adds hotplug MFD devices.
- `vprbrd_disconnect()` removes child devices and frees the shared state.

## Control Flow
On USB probe, the driver allocates zeroed state, initializes the shared mutex, records the `usb_device`, stores interface and platform-device driver data, then sends two control reads for major and minor version bytes. It logs the detected version, bus, and address, then calls `mfd_add_hotplug_devices()` so child devices are tied to USB hotplug lifetime. On failure after allocation, it frees the state. Disconnect removes MFD children, clears interface data, frees the state, and logs debug output.

## Dependencies
- USB core APIs and control transfer helpers.
- MFD hotplug-device support.
- Shared Viperboard definitions from `<linux/mfd/viperboard.h>`, including request IDs, control message type, timeout, and `struct vprbrd`.
- Child drivers for Viperboard GPIO, I2C, and ADC.

## Integration Points
- Child drivers retrieve shared USB state from parent driver data and serialize board commands through `vb->lock`.
- Hotplug MFD registration aligns child lifetimes with USB connect/disconnect.
- Firmware version is informational only; no feature gating is done here.

## Risks
- Version control-message failures are tolerated silently unless a one-byte response is returned, so a board with failed version reads can still create children.
- `dev_set_drvdata(&vb->pdev.dev, vb)` references an embedded platform device object from the shared structure, but this core file does not register that `pdev`; child expectations must match the Viperboard header/design.
- `vprbrd_probe()` returns success after child creation but does not take an extra USB device reference, relying on interface lifetime.

## Test/Build Signals
- Build requires USB, MFD core, mutex support, and Viperboard headers.
- Runtime success logs firmware version and USB location, then child devices should bind.
- Testing should cover connect/disconnect cycles, failed control-message responses, child command serialization, and removal while child operations are active.
