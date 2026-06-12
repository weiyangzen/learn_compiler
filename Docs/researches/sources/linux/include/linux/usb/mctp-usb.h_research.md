# Research: sources/linux/include/linux/usb/mctp-usb.h

## Purpose
Defines shared protocol-level data for the MCTP-over-USB transport binding based on DMTF DSP0283. The definitions are intended for both host and gadget drivers.

## Important APIs/Data Structures
`struct mctp_usb_hdr` is the packed transport header with a big-endian DMTF transport ID, reserved byte, and payload length byte. Constants define transfer sizing and protocol limits: `MCTP_USB_XFER_SIZE` is 512 bytes, `MCTP_USB_BTU` is 68 bytes, `MCTP_USB_MTU_MIN` equals the BTU, `MCTP_USB_MTU_MAX` is bounded by an 8-bit length minus the header, and `MCTP_USB_DMTF_ID` is `0x1ab4`.

## Control Flow
Host or gadget transport code prepends/parses `struct mctp_usb_hdr`, validates the ID, checks the length field, and fragments or bounds payloads according to the BTU/MTU constants.

## Dependencies
Depends on `linux/types.h` for fixed-width and big-endian integer types. The transport implementation supplies USB endpoint and packet movement logic.

## Integration Points
Integrates USB packet movement with the Management Component Transport Protocol stack by defining the USB-specific framing and payload limits.

## Risks
The header is wire ABI. Endianness of `id`, the 8-bit length limit, and the packed header layout must be preserved. Incorrect MTU calculations can accept oversized frames or truncate valid MCTP messages.

## Test/Build Signals
Signals include header encode/decode checks, rejection of wrong DMTF IDs, boundary tests around `MCTP_USB_MTU_MIN`/`MCTP_USB_MTU_MAX`, and successful MCTP packet exchange over USB transport endpoints.
