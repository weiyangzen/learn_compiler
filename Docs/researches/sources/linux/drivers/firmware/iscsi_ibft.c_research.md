# Research: sources/linux/drivers/firmware/iscsi_ibft.c

## Purpose
Exposes the iSCSI Boot Firmware Table to userspace through the generic iSCSI boot sysfs interface.

## Important APIs/data structures
Defines packed iBFT structures for control, initiator, NIC, and target records. `ibft_kobject` ties table memory to sysfs callbacks. Show/check callbacks translate fields into iSCSI boot attributes.

## Control flow
Module init finds the table via legacy ISA reservation or ACPI signatures, validates revision and checksum, creates an `iscsi_boot_kset`, scans control offsets, creates kobjects for initiator/NIC/target entries, links NIC entries to PCI devices when possible, and registers ACPI table metadata. Exit removes links and destroys the kset.

## Dependencies
Uses ACPI, optional `CONFIG_ISCSI_IBFT_FIND`, PCI lookup, `iscsi_boot_sysfs`, slab allocation, and iBFT physical address exported by `iscsi_ibft_find.c`.

## Integration points
Creates the `ibft` iSCSI boot sysfs tree consumed by initramfs and userspace networking/storage setup for iSCSI boot.

## Risks
Firmware offsets and lengths are untrusted. The code performs header checks and offset bounds, but string fields are still rendered from firmware offsets and lengths. CHAP secrets may be exposed if firmware provides them.

## Test/build signals
Runtime logs report whether iBFT was detected. Tests should validate sysfs attributes for ACPI-discovered and legacy-discovered tables, including malformed checksum/offset rejection.
