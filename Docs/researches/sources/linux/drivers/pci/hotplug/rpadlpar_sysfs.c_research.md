# Research: sources/linux/drivers/pci/hotplug/rpadlpar_sysfs.c

## Purpose
This file exposes the RPA DLPAR slot add/remove interface through sysfs under the PCI slots kset. It is the user-facing control surface for dynamic I/O slot operations.

## Important APIs and Data Structures
The public functions are `dlpar_sysfs_init()` and `dlpar_sysfs_exit()`. The file defines two `kobj_attribute`s, `add_slot` and `remove_slot`, grouped under a `control` kobject. It uses `MAX_DRC_NAME_LEN` from `rpaphp.h` and calls `dlpar_add_slot()` and `dlpar_remove_slot()` from `rpadlpar.h`.

## Control Flow
Initialization creates `control` below `pci_slots_kset->kobj` and installs the attribute group. A write to `add_slot` or `remove_slot` copies the DRC name from the input buffer, rejects overlength input by returning zero, strips a trailing newline, and invokes the corresponding core operation. Read handlers return `0\n`, functioning as placeholders rather than state reporters. Exit removes the group and drops the kobject reference.

## Dependencies
The file depends on sysfs/kobject APIs, PCI hotplug's `pci_slots_kset`, string handling, `rpaphp.h`, and the DLPAR core functions. It includes `../pci.h` for PCI internal declarations used in this subsystem.

## Integration Points
The module init path in `rpadlpar_core.c` calls `dlpar_sysfs_init()` after checking RTAS DLPAR capability. User writes to the sysfs files enter the core add/remove paths.

## Risks
Returning zero for too-long writes may be ambiguous to userspace and does not report `-EINVAL`. The sysfs frontend trusts the core for serialization and validation. If `pci_slots_kset` is unavailable or the group creation fails, DLPAR control cannot be used.

## Test and Build Signals
Build success confirms the sysfs attributes match the DLPAR declarations. Runtime checks include the presence of the `control/add_slot` and `control/remove_slot` files, correct error codes from bad DRC names, and successful byte-count returns for valid add/remove writes.
