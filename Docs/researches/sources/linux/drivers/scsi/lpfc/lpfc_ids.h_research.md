# Research: sources/linux/drivers/scsi/lpfc/lpfc_ids.h

## Purpose
Defines the PCI device ID match table for the `lpfc` Fibre Channel host bus adapter driver. The table tells the Linux PCI core which Emulex/Broadcom, ServerEngines, and ATTO Celerity/ThunderLink devices should bind to this driver.

## Important APIs/Data Structures
The central data structure is `const struct pci_device_id lpfc_id_table[]`. Each entry supplies vendor ID, device ID, subvendor ID, and subsystem ID fields using `PCI_VENDOR_ID_*`, `PCI_DEVICE_ID_*`, and `PCI_ANY_ID` macros from `<linux/pci.h>`.

Most Emulex/Broadcom and ServerEngines entries use wildcard subsystem matching with `PCI_ANY_ID`. The ATTO entries are narrower: they match specific ATTO vendor/device combinations together with ATTO subvendor and subsystem IDs for Celerity 16G/32G and ThunderLink FC variants. The table ends with the required all-zero sentinel `{ 0 }`.

## Control Flow
This header has no executable control flow. At driver registration time, lpfc code passes or exposes this table to the PCI driver registration mechanism. During PCI enumeration or hotplug, the PCI core compares discovered devices against the entries in order; on a match, the lpfc probe path may run for that device.

The effective flow is declarative: broad Emulex and ServerEngines matches accept any subsystem, while ATTO matches require a known subsystem ID. The sentinel terminates table scanning.

## Dependencies
The file depends on `<linux/pci.h>` for `struct pci_device_id`, `PCI_ANY_ID`, vendor constants, and device constants. It also depends on the surrounding kernel/lpfc build environment to provide all listed `PCI_DEVICE_ID_*` definitions for legacy adapters, Lancer/Skyhawk generations, G6/G7/G7P/G8 devices, virtual functions, ServerEngines devices, and ATTO models.

## Integration Points
The table integrates with the lpfc PCI driver declaration and module device-table export path, allowing kernel module autoloading and driver binding for supported hardware. It is also the policy boundary for supported PCI IDs: adding a new adapter, virtual function, OEM subsystem, or branded ATTO device requires a new entry here or in the included PCI ID definitions.

The wildcard entries connect hardware matching to the common lpfc probe logic, which then performs deeper capability discovery through SLI register and mailbox paths defined elsewhere. The precise ATTO subsystem entries prevent unrelated devices with the same high-level vendor/device pair from binding accidentally.

## Risks
Incorrect or missing IDs prevent supported adapters from binding or autoloading. Overly broad matches can bind lpfc to unsupported OEM boards or subsystem variants, leading to probe failures or unsafe hardware programming. Overly narrow ATTO subsystem matching can exclude legitimate product revisions if subsystem IDs change.

Because this file is often included directly by a C source file rather than used as a normal guarded header, duplicate inclusion would create duplicate definitions. The table must remain a single definition in the intended translation unit, and the sentinel must remain present.

## Test/Build Signals
Build coverage should compile the lpfc PCI driver and catch missing PCI ID macros or duplicate symbol problems. Static inspection should verify that `lpfc_id_table` is referenced by the driver and, where applicable, exported through the module device table.

Runtime validation should confirm module autoload and probe on representative Emulex/Broadcom physical functions, supported virtual functions, ServerEngines devices, and ATTO subsystem-specific products. Negative testing should check that unsupported subsystem variants do not match unexpectedly when subsystem fields are intentionally specific.
