# Research: sources/linux/drivers/scsi/sr_vendor.c

## Purpose
This file contains vendor-specific support for older or non-MMC SCSI CD-ROM drives, especially multisession and XA handling. It classifies drives, masks unsafe generic cdrom capabilities, issues vendor-specific commands to find the last-session offset, and provides a MODE SELECT helper for changing block length.

## Important APIs/data structures
Vendor classes are local constants: `VENDOR_SCSI3`, `VENDOR_NEC`, `VENDOR_TOSHIBA`, `VENDOR_WRITER`, and `VENDOR_CYGNAL_85ED`. Exported functions are `sr_vendor_init()`, `sr_set_blocklength()`, and `sr_cd_check()`.

The file uses `Scsi_CD` fields `vendor`, `readcd_known`, `cdi.mask`, `ms_offset`, `xa_flag`, and `device->sector_size`. Packet commands are built with `struct packet_command`, and MODE SELECT data uses `struct ccs_modesel_head`.

## Control flow
`sr_vendor_init()` defaults to SCSI-3/MMC, returns early for drives known to support READ_CD, and otherwise matches vendor/model strings. TYPE_WORM drives become writer-class, selected NEC and Beurer/Cygnal devices get capability masks to avoid unsupported or dangerous commands, and Toshiba drives get Toshiba-specific handling.

`sr_set_blocklength()` builds a MODE_SELECT command with an optional Toshiba density byte, sends it through `sr_do_ioctl()`, and updates `device->sector_size` on success. `sr_cd_check()` runs after media changes. It skips devices masked as not supporting multisession, issues the vendor-specific command sequence to find the last-session sector, updates `ms_offset`, checks XA state through `sr_disk_status()` and `sr_is_xa()`, restores 2048-byte sector size if needed, and masks multisession support if the drive cannot handle it.

## Dependencies
The file depends on Linux cdrom definitions, errno, string matching, BCD conversion, block allocation, SCSI headers, and `sr.h`. It relies on `sr_do_ioctl()`, `sr_disk_status()`, and `sr_is_xa()` from `sr_ioctl.c`.

## Integration points
`sr.c` calls `sr_vendor_init()` during probe and `sr_cd_check()` during disk revalidation. `sr_ioctl.c` calls `sr_set_blocklength()` when raw sector reads require a temporary sector-size change. Generic cdrom capability masks set here affect which operations user space sees as supported.

## Risks
Vendor/model string matching is conservative but fragile; misclassification can send unsupported commands or mask working features. Multisession command formats vary by vendor and use BCD/MSF conversions for older devices, so off-by-offset errors can expose the wrong session. The Cygnal path deliberately masks commands that can leave the device unrecoverable. Block-length changes must be restored to 2048 bytes to keep normal reads correct.

## Test/build signals
Build signals include correct prototypes against `sr.h` and availability of legacy SCSI command structures. Runtime validation should include MMC multisession discs, NEC/Toshiba/writer-class command paths where hardware is available, no-multisession fallback, XA flag detection with `xa_test`, and confirmation that `device->sector_size` is restored after vendor checks or raw reads.
