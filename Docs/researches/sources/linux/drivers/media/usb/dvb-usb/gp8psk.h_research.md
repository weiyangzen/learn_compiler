# Research: sources/linux/drivers/media/usb/dvb-usb/gp8psk.h

## Purpose
`gp8psk.h` is the common header for the Genpix DVB-S USB driver and frontend companion. It centralizes the log prefix, debug macros, and a small set of FX2/vendor command constants.

## Important APIs/Data Structures
The file declares `extern int dvb_usb_gp8psk_debug` and defines `deb_info()`, `deb_xfer()`, and `deb_rc()`. Command constants include `GET_USB_SPEED`, `RESET_FX2`, `FW_VERSION_READ`, `VENDOR_STRING_READ`, `PRODUCT_STRING_READ`, and `FW_BCD_VERSION_READ`.

## Control Flow
The header has no standalone control flow. Its constants and macros are consumed by `gp8psk.c` and likely by the frontend file to issue command-specific USB control transfers.

## Dependencies
It depends on `dvb-usb.h` for the DVB USB framework and debug helpers. It assumes the debug variable is defined by the main driver source.

## Integration Points
The log prefix `gp8psk` scopes framework logging. USB command constants are part of the board protocol used by control-transfer helpers and firmware/version queries.

## Risks
Only a subset of commands used by `gp8psk.c` is defined here; many operational commands come from `gp8psk-fe.h`. This split means protocol understanding requires both headers.

## Test/Build Signals
Compilation validates that the main source exports the debug variable and includes this header before using the debug macros. Runtime debug output depends on the module debug bitmask.
