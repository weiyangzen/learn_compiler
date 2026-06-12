# Research: sources/linux/arch/s390/pci/pci_sysfs.c

## Purpose
Exposes zPCI-specific function, slot, utility-string, recovery, and firmware-reporting attributes
through sysfs and binary sysfs files.

## Important APIs/Data Structures
Important interfaces are the generated read-only attributes created by `zpci_attr()`, writable
recovery path `recover_store()`, binary attributes `util_string` and `report_error`, the visibility
helper for the `index` attribute, the slot attribute `uid`, and the firmware-level group installed
by `__zpci_fw_sysfs_init()`.

## Control Flow
Most attributes are simple field formatters, but `recover_store()` is a full control path: it breaks
kernfs active protection, serializes via `state_lock`, removes the file to suppress concurrent
invocations, takes the PCI rescan/remove lock, removes and disables the device if needed, reenables
it, and rescans the bus. The binary `report_error` writer forwards a user-supplied payload to
`sclp_pci_report()` after basic size and offset validation.

## Dependencies
Depends on PCI core sysfs helpers, `drivers/pci/pci.h`, SCLP reporting, and the zPCI device
lifecycle helpers used for recovery. It also relies on the UID-uniqueness state maintained elsewhere
in the CLP code.

## Integration Points
Integration points are visible to both userspace and core PCI code: these attributes hang off each
PCI device and slot, expose utility strings, allow one-shot recovery, and surface firmware-report
plumbing. The file is therefore the main user-facing administrative interface for zPCI metadata.

## Risks
Risks include sysfs locking and teardown ordering, especially the deadlock avoidance around active
protection and `pci_rescan_remove_lock`. The recovery file is intentionally self-removing to
serialize operations, which is correct but surprising; malformed user payloads to `report_error` are
another obvious risk surface.

## Test/Build Signals
Build signals include the static attribute groups, binary attributes, and the `__init` firmware
sysfs setup function. Runtime validation is primarily manual: attribute presence, readable fields,
successful recovery operations, and correctly bounded binary writes.
