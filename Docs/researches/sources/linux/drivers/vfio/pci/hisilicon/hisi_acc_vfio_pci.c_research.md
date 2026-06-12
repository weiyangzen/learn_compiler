# Research: sources/linux/drivers/vfio/pci/hisilicon/hisi_acc_vfio_pci.c

## Purpose
This file implements a vfio-pci variant driver for HiSilicon ACC virtual functions, including live migration support for supported SEC, HPRE, and ZIP accelerator VFs.

## Important APIs and Data Structures
It uses `struct hisi_acc_vf_core_device`, `struct hisi_acc_vf_migration_file`, `struct acc_vf_data`, two `vfio_device_ops` variants, `vfio_migration_ops`, and a PCI driver table for Huawei accelerator VF device IDs. It wraps vfio-pci-core read/write/mmap/region operations to hide migration control space.

## Control Flow
Probe detects whether a VF has a supported PF QM and hardware version, then chooses generic or migration-capable ops. Open enables vfio-pci core and initializes QM migration mappings. Migration state transitions create anon migration files, save match data during pre-copy, stop the device and save full state during stop-copy, accept resume data, and reload VF state. Close disables migration files, unmaps control space when needed, and closes vfio-pci core.

## Dependencies
Dependencies include vfio-pci-core, VFIO migration helpers, debugfs, PCI AER reset callbacks, HiSilicon QM register/mailbox APIs, PF driver accessors for SEC/HPRE/ZIP, and IOMMUFD physical binding helpers.

## Integration Points
It registers as a PCI driver with `PCI_DRIVER_OVERRIDE_DEVICE_VFIO` IDs, uses vfio-pci-core for common PCI behavior, plugs standard IOMMUFD callbacks into VFIO ops, and adds optional vendor debugfs files under VFIO migration debugfs.

## Risks
Migration correctness depends on QM state matching, interrupt/RAS quiescence, cache writeback, PF/VF register layout, and correct hiding of BAR2 migration control regions from guests. Migration file lifetimes are reference-counted and disabled on state changes/reset. The sampled source contains duplicated declarations in a few snippets, so local compile results should be trusted over visual assumptions.

## Test and Build Signals
Signals include successful build with all HiSilicon dependencies, probe selecting migration ops only for eligible VFs, region size hiding for BAR2 in VF-control mode, migration state arc tests, save/resume file reads and writes, AER reset state reset, and debugfs migration data reporting.
