# Research: sources/linux/drivers/vfio/pci/hisilicon/hisi_acc_vfio_pci.h

## Purpose
This header defines HiSilicon ACC VFIO PCI migration constants, register offsets, saved-state layout, and per-device state structures.

## Important APIs and Data Structures
Important definitions include QM register offsets, migration magic/version values, `enum hw_drv_mode`, `struct acc_vf_data`, `struct hisi_acc_vf_migration_file`, and `struct hisi_acc_vf_core_device`.

## Control Flow
There is no executable flow in the header. Its structures drive migration save/resume, QM register access, debugfs dumps, BAR2 exposure decisions, and PF/VF hardware mode handling in `hisi_acc_vfio_pci.c`.

## Dependencies
It includes `linux/hisi_acc_qm.h` and relies on vfio-pci-core, VFIO migration state, PCI, mutex, and file structures from users.

## Integration Points
The C file uses `acc_vf_data` as the migration stream format and `hisi_acc_vf_core_device` as the vfio-pci-core wrapper. Constants map directly to QM hardware registers and PF/VF migration regions.

## Risks
The layout of `acc_vf_data` is migration ABI-sensitive; changes can break compatibility. Magic/version fields and `QM_MATCH_SIZE` govern whether resume data is accepted. Hardware mode comments explain distinct BAR2 exposure requirements that must remain synchronized with code.

## Test and Build Signals
Signals include compile-time use by the HiSilicon C file, migration data size equal to `sizeof(struct acc_vf_data)`, match-data validation using magic/version fields, and correct mode-specific BAR2 handling.
