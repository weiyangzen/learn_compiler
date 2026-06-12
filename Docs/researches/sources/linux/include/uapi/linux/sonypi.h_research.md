# Research: sources/linux/include/uapi/linux/sonypi.h

## Purpose
`sonypi.h` defines the legacy Sony Vaio laptop event IDs and misc-device controls. As a UAPI file, its main purpose is to freeze numeric constants, structure layouts, and feature flags that user programs and kernel code must interpret identically.

## Important APIs/data structures
Key declarations include structs/enums `none declared in this header`; ioctl or command macros `SONYPI_IOCGBRT, SONYPI_IOCSBRT, SONYPI_IOCGBAT1CAP, SONYPI_IOCGBAT1REM, SONYPI_IOCGBAT2CAP, SONYPI_IOCGBAT2REM, SONYPI_IOCGBATFLAGS, SONYPI_IOCGBLUE, SONYPI_IOCSBLUE, SONYPI_IOCGFAN, and 2 more`; and notable constants/attributes `SONYPI_EVENT_IGNORE, SONYPI_EVENT_JOGDIAL_DOWN, SONYPI_EVENT_JOGDIAL_UP, SONYPI_EVENT_JOGDIAL_DOWN_PRESSED, SONYPI_EVENT_JOGDIAL_UP_PRESSED, SONYPI_EVENT_JOGDIAL_PRESSED, SONYPI_EVENT_JOGDIAL_RELEASED, SONYPI_EVENT_CAPTURE_PRESSED, SONYPI_EVENT_CAPTURE_RELEASED, SONYPI_EVENT_CAPTURE_PARTIALPRESSED, SONYPI_EVENT_CAPTURE_PARTIALRELEASED, SONYPI_EVENT_FNKEY_ESC, SONYPI_EVENT_FNKEY_F1, SONYPI_EVENT_FNKEY_F2, and 75 more`.
The header exposes 90 preprocessor definitions, 0 named struct/union/enum references, and 0 enum entries or anonymous-enum constants detected from the file.

## Control flow
the sonypi device reports numeric events for jog dial, capture, Fn keys, Bluetooth, programmable keys, lid, battery, and zoom controls; user space queries or sets brightness, Bluetooth, fan, battery, and temperature via SONYPI_IOC* ioctls. The header itself has no executable control flow; it describes the data and command values that drive kernel dispatch in the relevant subsystem.

## Dependencies
Direct includes: <linux/types.h>. These are the only dependencies visible in the listed source file.

## Integration points
depends only on linux/types.h for fixed-width ioctl arguments and is consumed by old laptop hotkey daemons and the sonypi driver. Downstream user-space tools should include this header through the exported kernel UAPI or libc packaging rather than copying numeric values locally.

## Risks
many event numbers encode historical hardware quirks; applications should treat unknown event IDs as ignorable and not assume every ioctl exists on every model. Because this is exported ABI, reserved fields, padding, command numbers, and enum values should be treated as stable and extended only in compatible ways.

## Test/build signals
Build signal is primarily header self-consistency: the file should preprocess with its direct includes, compile in both C and userspace UAPI contexts where applicable, and keep generated ioctl/netlink constants stable. Practical tests are subsystem-specific: compile a small userspace include test for `sources/linux/include/uapi/linux/sonypi.h`, exercise representative ioctl/netlink/socket-option calls when hardware or kernel support exists, and verify that any struct-size changes are intentional ABI extensions.
