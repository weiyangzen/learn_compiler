# Research: sources/linux/drivers/net/wireless/purelifi/plfxlc/intf.h

## Purpose
This header defines the PLFXLC device protocol constants shared by USB, firmware, chip, and MAC code. It contains vendor request IDs, firmware command IDs, fixed identity lengths, the RX status trailer/header format, USB request enum values, and the generic firmware request packet layout.

## Important APIs/Data Structures
`struct rx_status` describes RX metadata: RSSI, rate index, padding, and CRC error count. `enum plf_usb_req_enum` defines request IDs for test, MAC, power, RX/TX, beacon, beacon interval, RTS/CTS rate, multicast hash, data TX, rate, and frequency. `struct plf_usb_req` is the 512-byte request envelope with big-endian ID and length.

## Control Flow
There is no executable control flow. `usb.c` fills `struct plf_usb_req` in `get_usb_req()`, `mac.c` prepends related control sets for TX frames, and `firmware.c` uses vendor request constants to talk to device boot/firmware modes.

## Dependencies
The header is intentionally minimal and defines `ETH_ALEN` locally along with protocol constants, avoiding broad includes. Users must provide endian types and helper functions through their own includes.

## Integration Points
It is included by `usb.h`, which makes these protocol definitions available to the rest of the PLFXLC driver. The values must match device firmware expectations for control endpoint requests and bulk data envelopes.

## Risks
Protocol constants are firmware ABI. Changing enum values, struct packing, or identity lengths would break device communication. The local `ETH_ALEN` definition can conflict conceptually with kernel Ethernet definitions if values ever diverge, although it currently matches the standard length.

## Test/Build Signals
Runtime validation includes correct parsing of RX status, successful USB request IDs for MAC/power/rate/data, and firmware download commands accepted by the device. Compile validation is visible through packed structure size and endian-field usage in USB and MAC code.
