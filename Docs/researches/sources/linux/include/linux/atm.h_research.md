# Research: sources/linux/include/linux/atm.h

## Purpose
This header provides the kernel wrapper around general ATM UAPI declarations and adds a compat ioctl structure for 32-bit userspace on 64-bit kernels.

## Important APIs and Data Structures
It includes `uapi/linux/atm.h` for public ATM protocol definitions. Under `CONFIG_COMPAT`, `struct compat_atmif_sioc` mirrors the ATM interface ioctl payload with an interface number, length, and compat userspace pointer.

## Control Flow
There is no runtime flow in this header. Compat ioctl paths use `compat_atmif_sioc` when translating 32-bit userspace arguments.

## Dependencies
The header depends on `uapi/linux/atm.h`. With compat enabled, it includes `linux/compat.h` for `compat_uptr_t`.

## Integration Points
ATM socket, device, and ioctl code include this header to access shared UAPI constants and compat payload shape.

## Risks
Compat translation must preserve pointer width and layout exactly. The header itself is minimal, so most behavioral risk is in call sites that copy this structure from or to userspace.

## Test and Build Signals
Build signals include ATM code with and without `CONFIG_COMPAT`. Runtime signals include native and compat ATM ioctl tests correctly passing interface numbers, lengths, and user pointers.
