# Research: sources/linux/drivers/gpu/drm/xe/xe_bo_evict.h

## Purpose
`xe_bo_evict.h` exposes device-wide BO eviction and restore operations used during suspend/resume, PCI removal, and pinned-BO tracking initialization.

## Important APIs/Data Structures
- `xe_bo_evict_all()` evicts all relevant BOs from VRAM.
- `xe_bo_evict_all_user()` evicts non-pinned user BOs.
- `xe_bo_notifier_prepare_all_pinned()` and `xe_bo_notifier_unprepare_all_pinned()` prepare/cleanup backup storage for pinned VRAM BOs.
- `xe_bo_restore_early()` and `xe_bo_restore_late()` restore pinned BO lists in the correct resume phase.
- `xe_bo_pci_dev_remove_all()` handles device removal memory evacuation/unmapping.
- `xe_bo_pinned_init()` initializes pinned tracking.

## Control Flow
The header defines phase-oriented entry points: prepare pinned BO backups before low-power states, evict user and pinned VRAM before power loss, restore early kernel BOs before GT init, restore late/external BOs after migration support is available, and unmap pinned DMA mappings on removal/fini.

## Dependencies
It forward-declares `struct xe_device` and depends on implementations in `xe_bo_evict.c` plus BO helpers in `xe_bo.c`. Callers must already understand device PM and probe/remove sequencing.

## Integration Points
`xe_device.c` includes this header for device creation/removal paths. PM code and notifier paths call the prepare/restore functions. Pinned list state is owned by `struct xe_device`.

## Risks
The API has ordering constraints that the type signature does not express. Calling late restore before GT migration is available, or skipping prepare/unprepare around suspend, can lose VRAM contents or leak backup BOs.

## Test/Build Signals
Compile coverage comes from device and PM paths. Suspend/resume, hibernation, dGPU VRAM eviction, and PCI removal tests are the meaningful runtime signals.
