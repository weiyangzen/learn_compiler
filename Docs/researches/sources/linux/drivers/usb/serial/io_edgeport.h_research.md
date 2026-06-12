# Research: sources/linux/drivers/usb/serial/io_edgeport.h

## Purpose
This header defines Edgeport Linux interface data shared by the Edgeport driver and vendor-descriptor definitions. Its central role is to describe product information read from Edgeport devices and to provide basic constants and byte helper macros needed by the driver.

## Important APIs and Data Structures
`MAX_RS232_PORTS` defines the maximum number of RS-232 ports per device as eight. `LOW8()` and `HIGH8()` extract low and high bytes for values such as UART divisors. The header includes `io_usbvend.h` for vendor request, descriptor, compatibility, and product constants. `struct edgeport_product_info` stores product ID, port count, product-info version, RS-232/RS-422/RS-485/server flags, ROM/RAM size, CPU and board revisions, boot firmware version, application firmware version, manufacturing descriptor date, hardware type, download-file selector, EPiC spec version, and EPiC compatibility bits.

## Control Flow
The header has no executable control flow. At runtime, `io_edgeport.c` fills `struct edgeport_product_info` either from EPiC descriptors or from manufacturing and boot descriptors read from device ROM, then consults its fields during firmware selection, capability checks, debug logging, and product-specific behavior.

## Dependencies
The header depends on kernel integer types such as `__u8`, `__u16`, `__u32`, and `__le16`, and on `struct edge_compatibility_bits` from `io_usbvend.h`. Consumers must include it in a context where Linux fixed-width USB types are available.

## Integration Points
`io_edgeport.c` uses this header for product state, maximum port sizing, byte extraction, and vendor definitions. `io_ionsp.h` also uses `MAX_RS232_PORTS` for interrupt status packet credit arrays, so this header anchors the Edgeport protocol's per-port sizing assumptions.

## Risks
The bitfield layout and little-endian fields must remain consistent with the descriptors the device firmware exposes. Incorrect product info can choose the wrong firmware image, misreport the number or type of serial ports, or enable commands that an EPiC-compatible device does not support. Because this header includes vendor definitions indirectly, changes in `io_usbvend.h` can alter the meaning of product-info fields without visible changes here.

## Test and Build Signals
Build signals include successful inclusion by `io_edgeport.c` and `io_ionsp.h` and correct resolution of `edge_compatibility_bits`. Runtime validation appears in Edgeport startup logs: descriptor parsing, reported port count, firmware version fields, hardware type, download-file selection, and EPiC capability display should match attached hardware.
