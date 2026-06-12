# Research: sources/linux/drivers/net/ieee802154/atusb.h

## Purpose

`atusb.h` defines the USB firmware protocol shared between the Linux ATUSB driver and ATUSB firmware. It names the USB vendor/product id, firmware request ids, hardware type ids, build-string size, request direction flags, and documents each vendor request's parameter layout.

## Important APIs/Data Structures

- `ATUSB_VENDOR_ID` and `ATUSB_PRODUCT_ID` identify the supported Qi Hardware IEEE 802.15.4 USB device.
- `ATUSB_BUILD_SIZE` caps the firmware build string read by the driver.
- `enum atusb_requests` assigns vendor request numbers for system status, firmware build, resets, debug/test commands, transceiver register/buffer/SRAM/SPI access, HardMAC RX/TX commands, and EEPROM EUI-64 access.
- The hardware type enum distinguishes ATUSB board revisions, RZUSB, and HULUSB variants.
- `ATUSB_REQ_FROM_DEV` and `ATUSB_REQ_TO_DEV` encode vendor USB control request direction/type values.

## Control Flow

- This header has no executable logic. The driver uses these constants to construct USB control requests and interpret firmware identity responses.
- The comment table acts as the protocol contract for direction, request code, `wValue`, `wIndex`, and transfer length for each firmware command.
- Firmware and kernel must keep the enum values synchronized for register access, TX/RX control, and EEPROM operations to work.

## Dependencies

- USB request type macros such as `USB_TYPE_VENDOR`, `USB_DIR_IN`, and `USB_DIR_OUT` are expected from USB headers in including files.
- The definitions are consumed by `atusb.c` and must match the firmware-side copy noted in the file header.

## Integration Points

- `atusb.c` uses `ATUSB_ID`, `ATUSB_BUILD`, `ATUSB_RF_RESET`, `ATUSB_REG_READ`, `ATUSB_REG_WRITE`, `ATUSB_RX_MODE`, `ATUSB_TX`, and `ATUSB_EUI64_READ` during probe and normal operation.
- The USB device id table in `atusb.c` uses the vendor/product constants from this header.
- Firmware hardware type ids select chip data and supported feature behavior in the driver.

## Risks

- Request id drift between kernel and firmware would silently route commands to the wrong firmware operation.
- The protocol comments are part of the practical interface; changing request parameters without updating firmware and driver together would break device setup or traffic.
- Hardware type ids affect chip selection in the driver, so misreported firmware ids can cause unsupported TX power/channel tables or probe failure.

## Test/Build Signals

- Build signal: `atusb.c` should compile using these constants for USB id matching and control message construction.
- Probe signal: `ATUSB_ID` should return a three-byte firmware identity that maps to a known hardware type.
- Protocol signal: register reads/writes, `ATUSB_RX_MODE`, `ATUSB_TX`, and `ATUSB_EUI64_READ` should behave according to the documented request table.
