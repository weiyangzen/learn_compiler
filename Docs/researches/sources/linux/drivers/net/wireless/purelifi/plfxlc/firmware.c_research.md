# Research: sources/linux/drivers/net/wireless/purelifi/plfxlc/firmware.c

## Purpose
This file handles firmware, FPGA, MAC address, serial number, and firmware-version exchange for PLFXLC USB devices. It selects firmware files by USB ID, performs vendor control requests/commands, downloads firmware data over control or bulk endpoints, and reads device identity values.

## Important APIs/Data Structures
Local helpers `send_vendor_request()` and `send_vendor_command()` wrap USB vendor control transfers. Public functions are `plfxlc_download_fpga()`, `plfxlc_download_xl_firmware()`, and `plfxlc_upload_mac_and_serial()`. `struct plfxlc_firmware_file` from `usb.h` tracks packed XL firmware subfile metadata.

## Control Flow
`plfxlc_download_fpga()` selects `plfxlc/lifi-x.bin` or `plfxlc/lifi-xc.bin`, requests firmware, asks the device for FPGA setup status, validates a magic byte, bit-reverses each firmware block, sends blocks over a bulk pipe selected by device status, checks FPGA state, and sends a final state command. `plfxlc_download_xl_firmware()` enters XL firmware mode, loads `plfxlc/lifi-xl.bin`, parses file offsets, sends each 64-byte control packet, and exits firmware mode. `plfxlc_upload_mac_and_serial()` reads MAC, serial, and firmware version through vendor requests.

## Dependencies
The file depends on Linux firmware loading, USB control/bulk APIs, bit reversal, unaligned little-endian reads, and constants from `mac.h` and `usb.h`. Firmware files must be available under `plfxlc/` in the firmware search path.

## Integration Points
`usb.c` calls identity upload early in probe and downloads XL firmware or FPGA data based on USB product ID after registering mac80211 hardware. The MAC address read here is passed to `plfxlc_mac_preinit_hw()`.

## Risks
The FPGA path allocates and frees per-block duplicated firmware buffers, which is simple but expensive. Some vendor control transfer return values are ignored, so bad status may only be caught by later magic/state checks. XL firmware parsing trusts packed offsets after a file-count limit, with size guards but limited validation of all offset ordering. Firmware download occurs after `ieee80211_register_hw()`, so probe error unwinding must unregister cleanly.

## Test/Build Signals
Runtime signals include successful `request_firmware()` for the selected file, valid FPGA magic/state bytes, no USB bulk/control errors, logged firmware version, and a valid permanent MAC address. Build signals require firmware API and USB support through PLFXLC dependencies.
