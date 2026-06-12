# Research: sources/linux/drivers/vfio/pci/pds/vfio_dev.h

## Purpose
This header defines the main PDS VFIO device container and declares helper functions shared across the PDS driver files.

## Important APIs/Data Structures
- `struct pds_vfio_pci_device` embeds `vfio_pci_core_device`, active save/restore migration files, dirty logging state, migration state mutex, current VFIO migration state, PDS notifier block, VF id, and PDS client id.
- Declared helpers expose VFIO ops, drvdata lookup, reset, and conversions to `struct pci_dev`/`struct device`.

## Control Flow
The structure is allocated at PCI probe, initialized through VFIO device init/open, used by all migration/logging command paths, and released through VFIO core remove/release. `state_mutex` serializes migration and dirty logging transitions.

## Dependencies
It includes Linux PCI and VFIO PCI core headers plus local `dirty.h` and `lm.h`, because the main device embeds those subsystem states.

## Integration Points
Every PDS source file uses this header as the common driver object contract. `pci_drv.c` allocates and registers the object; `vfio_dev.c` owns VFIO ops; `lm.c`, `dirty.c`, and `cmds.c` operate on its fields.

## Risks
This structure is the shared ownership boundary for file pointers, dirty logging state, notifier registration, and firmware client id. Changes to fields or initialization order can affect probe unwind, close, reset, and migration paths.

## Test/Build Signals
Compile success validates the local header dependencies are acyclic enough for all PDS objects. Runtime signals are clean access through helper conversions and consistent state across migration, dirty logging, PDS notifications, and remove.
