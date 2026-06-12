# Research: sources/linux/drivers/net/wireless/purelifi/plfxlc/usb.h

## Purpose
This header defines PLFXLC USB constants, device IDs, endpoint IDs, RX/TX state structures, station queue metadata, firmware file metadata, USB helper prototypes, and conversion helpers used by the PLFXLC driver.

## Important APIs/Data Structures
Key constants include supported vendor/product IDs, bulk/control timeouts, firmware buffer sizes, endpoint numbers, status message values, station flags, queue timer intervals, and max RX sizes. `struct plfxlc_usb_rx`, `struct plfxlc_usb_tx`, `struct plf_station`, `struct plfxlc_firmware_file`, and `struct plfxlc_usb` describe transport state. Public APIs include sync/async write requests, RX/TX enable/disable, hardware init, firmware download declarations, and identity upload.

## Control Flow
The header provides inline conversions from `plfxlc_usb` or `usb_interface` to `usb_device`/`ieee80211_hw`. Runtime lifecycle follows the prototypes: initialize USB state, enable TX/RX during probe, use async writes for data, disable paths on stop/reset/disconnect, and release the interface reference.

## Dependencies
It includes Linux completion, netdevice, spinlock, SKB, USB headers, and local `intf.h`. Its structures are embedded in `struct plfxlc_chip` and accessed by `usb.c`, `mac.c`, and `chip.c`.

## Integration Points
`usb.c` implements most declarations and owns the USB driver. `firmware.c` implements firmware/identity declarations. `mac.c` uses station queues and conversion helpers for TX/RX flow. `chip.c` uses request helpers for control operations.

## Risks
Endpoint IDs, message offsets, and status values are hardware/firmware ABI. The station array includes a broadcast slot beyond `AP_USER_LIMIT`; loops must respect `MAX_STA_NUM` versus `MAX_STA_NUM - 1`. Declared `plfxlc_usb_tx()` has no implementation in the assigned source set, so unused declarations should be checked before API expansion.

## Test/Build Signals
Compile validation comes from consistent structure usage across PLFXLC files. Runtime signals include matching USB IDs, correct endpoint selection, stable station queue behavior, timer operation, RX/TX flags, and firmware metadata parsing.
