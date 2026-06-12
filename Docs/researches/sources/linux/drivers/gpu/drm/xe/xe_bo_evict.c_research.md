# Research: sources/linux/drivers/gpu/drm/xe/xe_bo_evict.c

## Purpose
`xe_bo_evict.c` coordinates device-wide BO eviction, pinned BO backup/restore, and DMA unmapping for suspend, resume, and PCI removal. It turns per-BO helpers from `xe_bo.c` into ordered operations over the Xe device pinned lists.

## Important APIs/Data Structures
- `xe_bo_apply_to_pinned()` is the central list walker. It takes `xe->pinned.lock`, temporarily moves BOs to a local list, references each BO while unlocked, invokes a callback, and splices processed BOs into the target list.
- Public operations include `xe_bo_notifier_prepare_all_pinned()`, `xe_bo_notifier_unprepare_all_pinned()`, `xe_bo_evict_all_user()`, `xe_bo_evict_all()`, `xe_bo_restore_early()`, `xe_bo_restore_late()`, `xe_bo_pci_dev_remove_all()`, and `xe_bo_pinned_init()`.
- Pinned lists are divided into early kernel BOs, late kernel BOs, late external BOs, and evicted lists under `xe->pinned`.

## Control Flow
Suspend preparation preallocates backup pages for early kernel, late kernel, and external pinned VRAM BOs. Full eviction first calls TTM manager eviction for non-pinned user memory, then evicts late external and late kernel BOs, waits for tile migration, and finally evicts early kernel BOs. Resume restores early BOs before GT initialization and late BOs after GT/migration is available, remapping GGTT entries where required. PCI removal evicts/purges manager memory and unmaps pinned DMA mappings.

## Dependencies
This file depends on `xe_bo.c` pinned save/restore helpers, TTM resource manager eviction, tile migration waits, GGTT map helpers, and `xe_device` pinned-list state. It also depends on platform checks such as dGPU and flat CCS handling.

## Integration Points
`xe_device_create()` initializes pinned tracking through `xe_bo_pinned_init()`. `xe_device_remove()` uses `xe_bo_pci_dev_remove_all()`. PM notifier and suspend/resume flows use prepare, evict, restore, and unprepare functions.

## Risks
Pinned-list iteration deliberately drops the spinlock while invoking callbacks; callbacks must tolerate unpin races, and the walker checks for empty links on failure. Ordering is critical because early kernel BOs may be needed by migration, while late/external BOs can use GPU migration. Error handling may leave BOs on original lists for retry.

## Test/Build Signals
Meaningful tests include dGPU suspend/resume, hibernation, flat-CCS iGPU hibernation, external pinned DMA-buf handling, and PCI hot-remove. Build coverage validates callback signatures and pinned list field names.
