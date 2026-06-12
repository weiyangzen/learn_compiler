# Research: sources/linux/include/linux/usb/iowarrior.h

## Purpose
Defines the user-kernel ioctl ABI for Code Mercenaries IO-Warrior USB devices.

## Important APIs/Data Structures
`IOW_WRITE`, `IOW_READ`, and `IOW_GETINFO` are ioctl numbers based on `CODEMERCS_MAGIC_NUMBER`. `struct iowarrior_info` exposes vendor/product, serial, revision, speed, power, interface number, and report size to userspace.

## Control Flow
Userspace opens the IO-Warrior character device and issues read/write/info ioctls. The driver decodes these ioctl numbers and copies buffers or the `iowarrior_info` structure across the user-kernel boundary.

## Dependencies
Uses ioctl encoding macros and fixed-width UAPI-style integer types. The ABI is intentionally compatible with older userspace.

## Integration Points
Consumed by the IO-Warrior USB driver and userspace tools that control Code Mercenaries GPIO/I/O devices.

## Risks
This is ABI: field sizes, serial length, and ioctl numbers cannot change without breaking userspace. The `_IOW` and `_IOR` directions depend on driver-side copy semantics being implemented correctly.

## Test/Build Signals
Build signal is successful inclusion by the IO-Warrior driver and userspace headers. Runtime signals include ioctl compatibility on 32/64-bit systems, valid info reporting, and correct handling of report-sized data buffers.
