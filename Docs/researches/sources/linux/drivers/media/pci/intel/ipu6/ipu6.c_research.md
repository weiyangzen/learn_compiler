# Research: sources/linux/drivers/media/pci/intel/ipu6/ipu6.c

## Purpose
This file is the root Intel IPU6 PCI driver. It identifies supported PCI devices, selects firmware and platform data by hardware version, initializes buttress and firmware authentication, creates ISYS and PSYS auxiliary devices, initializes MMUs, and handles PCI/system/runtime PM and reset recovery.

## Important APIs/Data Structures
Important structures include `struct ipu6_cell_program`, static `isys_ipdata`, static `psys_ipdata`, and buttress control descriptors for ISYS/PSYS. Publicly exported `ipu6_configure_spc()` programs SPC boot state using either secure-mode IMR package directory offset or CPD package directory data. Driver registration is via `ipu6_pci_driver`.

## Control Flow
`ipu6_pci_probe()` enables PCI, maps BAR0, selects `hw_ver` and firmware name from PCI ID, initializes platform data, sets DMA mask, configures MSI policy, initializes buttress, requests and validates firmware, creates ISYS and PSYS bus devices, initializes PSYS MMU, maps firmware/package directory, requests IRQ, authenticates firmware, then enables runtime PM. Removal reverses IRQ, package directory, firmware mapping, bus devices, runtime PM, firmware release, and MMU cleanup. Resume paths restore buttress state and reauthenticate when needed.

## Dependencies
The file depends on PCI, DMA, firmware loading, runtime PM, IPU bridge, IPU6 bus, buttress, CPD, ISYS, MMU, and platform register headers.

## Integration Points
It is the parent of the ISYS and PSYS auxiliary devices. It passes `struct ipu6_isys_pdata` and `struct ipu6_psys_pdata`, supplies `struct ipu6_hw_variants` to MMU init, and exposes firmware state through `struct ipu6_device`.

## Risks
Probe failure unwinding spans firmware, MMU, bus devices, runtime PM, and IRQ allocation. Static platform data is mutated by `ipu6_internal_pdata_init()`, so hardware-version-specific fields must be set before auxiliary devices probe. Secure and non-secure firmware paths differ and must stay consistent.

## Test/Build Signals
Build signals include PCI device table linkage and module registration. Runtime signals include successful firmware request/validation/authentication, ISYS/PSYS auxiliary device creation, MMU hardware init, interrupt registration, SKU/hardware-version log output, and PM resume without IPC reset failures.
