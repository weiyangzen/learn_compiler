# Research: sources/linux/include/linux/serdev.h

## Purpose
This header defines the serial device bus interface used for devices attached behind UART controllers. It provides client device/driver types, controller types, data transfer APIs, modem-control helpers, and TTY/ACPI/OF integration hooks.

## Important APIs/Data Structures
Key structures are `struct serdev_device_ops`, `struct serdev_device`, `struct serdev_device_driver`, `struct serdev_controller_ops`, and `struct serdev_controller`. APIs include allocation/add/remove for devices and controllers, open/close, baud rate and flow control, write buffer/write with timeout, wait-until-sent, modem control get/set, break control, parity setting, driver registration macros, `serdev_controller_receive_buf()`, and `serdev_controller_write_wakeup()`. Helper enums include `enum serdev_parity`.

## Control Flow
A UART-backed controller registers a `serdev_controller` with controller operations. Firmware or bus code adds a `serdev_device`, a `serdev_device_driver` probes it, sets client ops, opens the device, configures baud/flow/parity, and exchanges data. Incoming bytes flow from controller code to `serdev_controller_receive_buf()`, which calls the client's `receive_buf()` callback. Transmit readiness flows through `serdev_controller_write_wakeup()`.

## Dependencies
The header includes device, errno, module, mutex, OF, poll timeout, termios, and tty modem-bit definitions. Main runtime APIs are gated by `CONFIG_SERIAL_DEV_BUS`; TTY port registration is gated by `CONFIG_SERIAL_DEV_CTRL_TTYPORT`; ACPI and OF helpers are gated by their respective configurations.

## Integration Points
It integrates UART controller drivers, Bluetooth/GNSS/NFC/modem-style serial clients, TTY core bridging, ACPI UART SerialBus resources, and device-tree controller lookup.

## Risks
Disabled configurations return `-ENODEV`, `-EOPNOTSUPP`, `0`, or no-op depending on function, so callers must handle feature absence. Receive and write-wakeup callbacks can happen from controller contexts with strict locking expectations. Private-data and device-reference helpers require normal driver-model lifetime rules.

## Test/Build Signals
Build signals include serial device bus, TTY controller, ACPI, and OF configuration combinations. Runtime signals include successful driver probe, baud/flow setup, transmit completion, receive callback byte counts, CTS/RTS behavior, and clean device/controller removal.
