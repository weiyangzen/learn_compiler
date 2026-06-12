# Research: sources/linux/drivers/usb/storage/unusual_uas.h

## Purpose
This header is the unusual-device table fragment for USB Attached SCSI devices. It records UAS-specific device quirks such as disabling UAS, limiting SCSI commands, ignoring residues, marking broken FUA, and forcing synchronization behavior.

## Important APIs/Data Structures
- Uses caller-defined `UNUSUAL_DEV(...)`; the file must be included only after that macro is defined.
- Contains 23 `UNUSUAL_DEV` entries sorted by vendor/product guidance in the comments.
- Quirk flags include `US_FL_IGNORE_UAS`, `US_FL_NO_REPORT_OPCODES`, `US_FL_NO_SAME`, `US_FL_NO_ATA_1X`, `US_FL_IGNORE_RESIDUE`, `US_FL_BROKEN_FUA`, `US_FL_NO_REPORT_LUNS`, and `US_FL_ALWAYS_SYNC`.

## Control Flow
There is no executable flow in the header. At compile time, `uas.c` expands the entries into `uas_usb_ids[]`; at runtime, `uas_use_uas_driver()` receives the `driver_info` flags and either allows UAS, adjusts SCSI behavior, or falls back to usb-storage when `US_FL_IGNORE_UAS` is set.

## Dependencies
- Depends on usb-storage quirk definitions from `<linux/usb_usual.h>`.
- Depends on the including file's `UNUSUAL_DEV` macro layout.
- Comments document required submission data such as `lsusb -v`, but the table itself is pure source metadata.

## Integration Points
- Included by `uas.c` while building the UAS USB ID table.
- Its flags are consumed by `uas-detect.h` and by `uas_sdev_configure()`/`uas_target_alloc()` to configure SCSI device behavior.
- Some entries intentionally force fallback to the classic usb-storage driver.

## Risks
- Incorrect `US_FL_IGNORE_UAS` can unnecessarily reduce performance or, if missing, leave broken bridges on an unstable UAS path.
- VID/PID-only matching can affect multiple enclosures sharing bridge chips.
- Quirk flags directly alter SCSI command availability and cache/FUA behavior, so wrong flags can cause data-integrity or compatibility regressions.

## Test/Build Signals
- Build signal is successful expansion into `uas_usb_ids[]` and module device table generation.
- Runtime signals include correct UAS binding/fallback, limited max sectors or command suppression where flagged, and stable I/O on listed bridge devices.
