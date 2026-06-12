# Research: sources/linux/drivers/pci/vpd.c

## Purpose
This file implements PCI Vital Product Data support for devices exposing the PCI VPD capability. It provides bounded read/write helpers, sysfs binary attribute plumbing for `vpd`, buffer allocation/parsing helpers for VPD tags and keywords, checksum validation, and quirks for devices whose VPD is shared or malformed.

## Important APIs/data structures
- `struct pci_dev::vpd` carries the capability offset, discovered length, and `vpd.lock`.
- Public helpers include `pci_vpd_init()`, `pci_read_vpd()`, `pci_read_vpd_any()`, `pci_write_vpd()`, `pci_write_vpd_any()`, `pci_vpd_alloc()`, `pci_vpd_find_id_string()`, `pci_vpd_find_ro_info_keyword()`, and `pci_vpd_check_csum()`.
- `pci_vpd_size()` parses large and short resource data tags to find the safe VPD length, using `PCI_VPD_SZ_INVALID` to disable unusable VPD.
- `pci_dev_vpd_attr_group` exposes the `vpd` sysfs binary attribute when `vpd.cap` is present.

## Control flow
`pci_vpd_init()` discovers the VPD capability unless a quirk pre-marked the length invalid. Reads and writes first call `pci_vpd_available()`, which lazily computes the parsed VPD size when bounded access is requested. `pci_vpd_read()` issues aligned PCI config writes to the VPD address register, waits for completion with `pci_vpd_wait()`, then extracts bytes from the returned dword. `pci_vpd_write()` requires dword alignment, writes data first, sets the address/write flag, and waits for the hardware to clear completion. Sysfs access optionally redirects nonzero functions to function 0 via `PCI_DEV_FLAGS_VPD_REF_F0`, wraps the operation in PCI runtime PM config access, and drops the function-0 reference afterward.

## Dependencies
The code depends on the PCI core config accessors, PCI capability constants, runtime PM helpers, unaligned little-endian helpers, kernel mutexes, jiffies, signal checks, and optional PCI fixup infrastructure under `CONFIG_PCI_QUIRKS`.

## Integration points
The exported VPD functions are consumed by PCI drivers and core code needing raw VPD bytes or parsed RO keywords. The sysfs attribute group integrates with PCI device attribute registration. Quirks integrate through `DECLARE_PCI_FIXUP_*` and mutate `dev->vpd.len` or `dev->dev_flags` before normal access.

## Risks
VPD hardware may hang or respond slowly, so `pci_vpd_wait()` has a timeout and warns about likely firmware bugs. Incorrect length parsing can make accesses unsafe, so malformed first tags disable VPD while malformed later tags cap access to the parsed prefix. Function-0 sharing assumes identical class/vendor/device among functions. Writes reject unaligned offsets and sizes; callers using `pci_write_vpd_any()` bypass parsed-size protection.

## Test/build signals
Build coverage comes from the PCI core build and `CONFIG_PCI_QUIRKS` branches. Runtime signals include sysfs `vpd` reads/writes, timeout warnings from `pci_vpd_wait()`, disabled VPD quirk warnings, successful keyword lookup/checksum results, and correct behavior on devices with shared function-0 VPD.
