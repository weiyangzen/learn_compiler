# Research: sources/linux/drivers/usb/serial/io_usbvend.h

## Purpose
This header provides vendor-specific USB, product-ID, descriptor, firmware, I2C, and manufacturing definitions for Inside Out Networks Edgeport-compatible devices. In this file group, `io_ti.c` uses it to match Edgeport product IDs, inspect and update TI I2C firmware records, validate manufacturing descriptors, and reason about CPU/board revision and I2C size.

## Important APIs and Data Structures
The header defines vendor IDs for ION, TI, Axiohm, NCR, Symbol, and related OEM device IDs. It maps a large range of Edgeport product IDs across generations, including TI Edgeport one-port/two-port devices, software-switchable RS232/RS422/RS485 variants, Watchport devices, PlusPower devices, and OEM/rebranded IDs.

For protocol support it defines ION vendor request IDs such as reset, EPiC descriptor retrieval, RAM/ROM read/write, execute-download-code, suspend control, and IOSP send/receive. `struct edge_compatibility_bits` and `struct edge_compatibility_descriptor` describe EPiC compatibility capabilities. `struct edge_manuf_descriptor` and `struct edge_boot_descriptor` model older ROM manufacturing and boot descriptors.

The TI UMP section defines chip signatures `UMP5152` and `UMP3410`, I2C descriptor types including firmware basic, firmware auto, firmware blank `0xf2`, Watchport version/calibration, and ION-specific descriptor type 0. `struct ti_i2c_desc`, `struct ti_i2c_firmware_rec`, `struct watchport_firmware_version`, `struct ti_i2c_image_header`, `struct ti_basic_descriptor`, and `struct edge_ti_manuf_descriptor` model the I2C records consumed by `io_ti.c`. Macros such as `TI_GET_CPU_REVISION()`, `TI_GET_BOARD_REVISION()`, `TI_GET_I2C_SIZE()`, and `TI_MAX_I2C_SIZE` provide decoding and bounds for those records.

## Control Flow
This header contains no executable code, but it strongly shapes the Edgeport control flow. `io_ti.c` uses product IDs from this header in USB device ID tables; during startup it reads I2C descriptor chains, compares descriptor `Type` fields against the I2C constants, bounds the search by `TI_MAX_I2C_SIZE`, validates `struct ti_i2c_desc` checksums, extracts firmware version from `struct ti_i2c_firmware_rec`, rewrites firmware type records to `I2C_DESC_TYPE_FIRMWARE_BLANK` for update flows, and rejects devices with low decoded CPU revision unless the module parameter allows it.

## Dependencies
The header depends on Linux fixed-width USB-style integer types (`__u8`, `__u16`, `__u32`, `__le16`) and packed structure layout. It is included by `io_ti.c` after Linux USB headers and next to `io_16654.h` and `io_ti.h`. The values must remain synchronized with Edgeport firmware and EEPROM/I2C formats.

## Integration Points
The product IDs integrate USB enumeration with the Edgeport TI driver tables. I2C descriptor structures integrate the firmware loader path with device EEPROM contents. Compatibility descriptors and request IDs document capabilities for Edgeport-compatible devices, even where this specific TI driver mostly uses the TI UMP I2C definitions. Manufacturing descriptor fields provide the bridge between hardware identity, port count metadata, CPU revision checks, and software-switchable UART mode support.

## Risks
This is an ABI header for vendor firmware, so incorrect IDs, descriptor sizes, packing, or endian annotations can cause wrong device binding or unsafe firmware updates. Some macros use older C/comment style and `MAKE_USB_PRODUCT_ID()` uses logical OR rather than bitwise OR, so consumers should be careful before relying on it for new computed IDs. Product-ID overlap and generation/OEM encoding are maintenance risks because broad ID tables can bind devices with unexpected endpoint layouts or firmware behavior. Descriptor fields are consumed from hardware memory, so preserving packed layout and bounds checks in users is critical.

## Test and Build Signals
Build signals include successful compilation of `io_ti.c` and any other Edgeport drivers that reference these constants. Runtime signals include correct matching of listed ION/OEM product IDs, valid descriptor-chain traversal to an ION manufacturing descriptor, expected firmware version comparison/update behavior, correct CPU/board revision decoding, and safe rejection of invalid signatures or oversized descriptor chains.
