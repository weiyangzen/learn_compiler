# Research: sources/linux/net/bluetooth/hidp/Kconfig

## Purpose

This Kconfig file declares the build-time option for Bluetooth HIDP support. HIDP is the transport layer used by the Bluetooth Human Interface Device Profile to carry HID reports over Bluetooth BR/EDR L2CAP channels.

## Important APIs and Data Structures

- `config BT_HIDP` is a tristate option named `HIDP protocol support`.
- The option depends on `BT_BREDR` and `HID`.
- The help text documents that the feature can be built into the kernel or built as the `hidp` module.

## Control Flow

Kconfig evaluation exposes `BT_HIDP` only when BR/EDR Bluetooth support and HID support are available. The selected value later drives the HIDP Makefile through `CONFIG_BT_HIDP`.

## Dependencies

- `BT_BREDR` is required because this HIDP implementation is for Bluetooth classic HID over L2CAP.
- `HID` is required because `core.c` can create `struct hid_device` instances and register them with the HID subsystem.
- The module path also depends on Bluetooth socket/protocol registration code compiled elsewhere in the Bluetooth stack.

## Integration Points

- `CONFIG_BT_HIDP=y` links HIDP into the kernel image.
- `CONFIG_BT_HIDP=m` builds the `hidp` kernel module.
- `CONFIG_BT_HIDP` is consumed by `sources/linux/net/bluetooth/hidp/Makefile`.

## Risks

- Enabling HIDP without the HID subsystem would leave the protocol unable to register HID devices, which is why the dependency is explicit.
- HIDP is BR/EDR-specific here; enabling it does not provide HID over GATT functionality.
- As a tristate option, module builds require module init/exit and alias metadata in `core.c` to remain correct.

## Test and Build Signals

- Build signal for built-in mode: `BT_HIDP=y` should include HIDP objects in the kernel Bluetooth build.
- Build signal for module mode: `BT_HIDP=m` should produce a `hidp` module.
- Configuration tools should hide the option unless `BT_BREDR` and `HID` are enabled.
