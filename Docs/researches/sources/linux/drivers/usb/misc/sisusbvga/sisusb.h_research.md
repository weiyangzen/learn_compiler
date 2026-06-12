# Research: sources/linux/drivers/usb/misc/sisusbvga/sisusb.h

## Purpose
This header defines the core state, USB transport constants, register addresses, packet layout, version values, and userspace ioctl ABI for the sisusbvga USB2VGA driver.

## Important APIs/data structures
`struct sisusb_usb_data` is the central runtime object for the driver. It tracks the USB device/interface, kref lifetime, wait queue, mutex, interface/minor/open/present/ready state, input/output buffers, URBs, outbound URB contexts, VRAM/MMIO/IO bases and sizes, initialization flags, and detected chip identity.

`struct sisusb_packet` describes the packed 10-byte bridge packet with header, address, and data fields. `struct sisusb_info` and `struct sisusb_command` define ioctl data exchanged with userspace. IOCTL numbers include `SISUSB_COMMAND`, `SISUSB_GET_CONFIG_SIZE`, and `SISUSB_GET_CONFIG`.

## Control flow
This header has no executable control flow, but it defines macros that affect runtime behavior in including files. `SISUSB_CORRECT_ENDIANNESS_PACKET()` rewrites packet fields to little endian on big-endian builds. `to_sisusb_dev()` maps a `kref` back to the driver object. Constants define endpoint numbers, URB status flags, and command opcodes used by the implementation.

## Dependencies
The header depends on mutex and VT kernel headers and includes `sisusb_struct.h` for mode-switching table types. It assumes inclusion in kernel code that has USB, kref, wait queue, URB, and ioctl definitions available.

## Integration points
The main sisusbvga implementation includes this header for device state, transport packet formatting, register offsets, and ioctl ABI. Userspace tools must match the structures and command constants if they issue the driver's ioctls.

## Risks
The ioctl structures are ABI, so field size or layout changes would break userspace. Endpoint constants encode hardware-specific assumptions about Net2280/SiS315 transport. Endianness rules differ by memory, MMIO, and I/O spaces; callers must not apply blanket byte swapping. The header includes VT support unconditionally, tying this driver interface to console/mode-switching code.

## Test/build signals
Build signals include successful compilation of the sisusbvga driver and UAPI-compatible ioctl structure sizes. Runtime signals include correct packet endianness on big-endian systems, stable ioctl behavior, valid endpoint use, and consistent minor/version reporting through `SISUSB_GET_CONFIG`.
