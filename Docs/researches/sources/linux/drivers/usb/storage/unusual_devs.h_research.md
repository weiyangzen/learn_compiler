# Research: sources/linux/drivers/usb/storage/unusual_devs.h

## Purpose
This is the main unusual-device table fragment for classic usb-storage. It records device-specific USB IDs, bcdDevice ranges, vendor/product strings, protocol/transport overrides, initializer callbacks, and quirk flags for a large set of mass-storage devices and bridge firmware.

## Important APIs/Data Structures
- Uses caller-defined `UNUSUAL_DEV(...)`, `COMPLIANT_DEV(...)`, and `USUAL_DEV(...)` macros.
- Contains hundreds of `UNUSUAL_DEV` rows, one `COMPLIANT_DEV` row, generic `USUAL_DEV` interface rows for CB/CBI/Bulk combinations, and includes `unusual_uas.h` near the end.
- Flags seen in this file include capacity, inquiry, residue, sense, sync, FUA, ATA pass-through, READ/WRITE command, LUN, and UAS-ignore quirks.
- Rows can name initializers such as specialized modem/card-reader setup functions or leave them `NULL`.

## Control Flow
There is no direct runtime control flow. The file is expanded differently by different includers: `usual-tables.c` turns it into `usb_storage_usb_ids[]`, while `usb.c` turns it into the parallel `us_unusual_dev_list[]`. Runtime probe then matches an ID table row and uses the same index to fetch protocol, transport, initializer, and display metadata.

## Dependencies
- Depends on the including file to define compatible macros before inclusion.
- Depends on usb-storage protocol constants, transport constants, initializer declarations, and quirk flags.
- Includes `unusual_uas.h`, so UAS quirk entries are part of this table expansion when macros are available.

## Integration Points
- `usb_storage_usb_ids[]` in `usual-tables.c` is the USB driver's match table.
- `us_unusual_dev_list[]` in `usb.c` is the metadata table used after matching.
- Probe code in `usb.c` relies on these two expansions remaining line-for-line parallel.
- Quirk flags flow into `get_device_info()`, `usb_stor_adjust_quirks()`, transport selection, protocol handling, and SCSI device setup.

## Risks
- This file is highly order-sensitive; adding or removing entries without preserving parallel expansion breaks probe metadata selection.
- Broad or overlapping bcdDevice ranges can apply quirks to the wrong firmware.
- Macro field-order mistakes may compile but produce incorrect USB IDs or runtime callbacks.
- Including `unusual_uas.h` couples classic usb-storage and UAS quirk coverage.

## Test/Build Signals
- Build signal is clean macro expansion in both `usual-tables.c` and `usb.c`.
- Runtime signals include correct VID/PID matching, expected quirk log messages, correct protocol/transport choice, and stable behavior for devices requiring listed quirks.
