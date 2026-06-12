# Research: sources/linux/include/linux/usb/usbio.h

## Purpose
Defines a USBIO protocol and auxiliary bus interface used to expose USB-attached GPIO and I2C functions. It describes packet headers, command layouts, quirks, and helpers for auxiliary client drivers.

## Important APIs/Data Structures
Important definitions include client names `USBIO_GPIO_CLIENT` and `USBIO_I2C_CLIENT`, quirk bits, packet-type constants, `usbio_packet_header`, control and bulk packet structures, GPIO command/config enums and descriptors, I2C command/capability structures, plus helper APIs for acquiring a USBIO device, releasing it, reading buffer sizes and quirks, and binding ACPI IDs.

## Control Flow
A USBIO parent enumerates capabilities, creates auxiliary devices for GPIO and I2C clients, and exchanges typed control or bulk packets. Client drivers acquire the auxiliary device, inspect quirks and buffer limits, send init/read/write/uninit commands, then release the device.

## Dependencies
Includes `linux/auxiliary_bus.h`, byteorder, list, and types. It also references ACPI device IDs through the `usbio_acpi_bind` declaration.

## Integration Points
Integrates USB device transport with kernel GPIO and I2C subsystems through auxiliary child drivers. ACPI binding connects platform-described consumers to USBIO functions.

## Risks
Packet structures use little-endian wire fields and fixed capability limits, so endian conversion and bounds checks are required. Quirk bits materially change transaction format and maximum lengths. Multiple auxiliary clients need lifetime and acquisition serialization.

## Test/Build Signals
Build signals are USBIO parent, GPIO, and I2C auxiliary client builds. Runtime validation should cover capability discovery, quirk handling, GPIO bank limits, I2C transfer chunking, ACPI binding, and disconnect while a client has acquired the device.
