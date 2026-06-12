# Research: sources/linux/drivers/firmware/iscsi_ibft_find.c

## Purpose
Scans low legacy memory for an iSCSI Boot Firmware Table and reserves it early so the later iBFT sysfs driver can parse it.

## Important APIs/data structures
Exports `ibft_phys_addr`. `reserve_ibft_region()` scans for signatures `"iBFT"` and `"BIFT"` between `IBFT_START` and `IBFT_END`, skipping VGA memory.

## Control flow
On non-UEFI boots, early code maps low memory one page at a time, checks 16-byte aligned locations for signatures, reads the table length, validates the table stays below the search limit, records the physical address, reserves the page-aligned table with memblock, and unmaps.

## Dependencies
Uses EFI boot detection, early memremap, memblock reservation, ACPI/iBFT constants, and architecture low-memory definitions.

## Integration points
`iscsi_ibft.c` uses `ibft_phys_addr` when `CONFIG_ISCSI_IBFT_FIND` is enabled and ACPI discovery is not available.

## Risks
The scan intentionally skips UEFI because the iBFT spec requires ACPI on UEFI. It trusts the length field enough to reserve memory after a bounds check.

## Test/build signals
Boot logs show `iBFT found at ...` when a legacy table is detected. Test with BIOS-style iBFT placement and with UEFI to confirm scanning is bypassed.
