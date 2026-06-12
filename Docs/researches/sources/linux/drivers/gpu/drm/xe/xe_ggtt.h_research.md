# Research: sources/linux/drivers/gpu/drm/xe/xe_ggtt.h

## Purpose
`xe_ggtt.h` declares the public GGTT management API used by BO, display, GuC, migration, and SR-IOV code.

## Important APIs/data structures
The header exposes allocation/init, start/size queries, node insertion/removal/transform, node page-table-size, BO mapping/insert/remove, largest-hole, dump/print-holes, PTE flag/read helpers, node address/size, optional PCI-IOV assign/save/load, and lockdep helper `xe_ggtt_might_lock()`.

## Control flow
Inline flow is limited to a no-op `xe_ggtt_might_lock()` when lockdep is disabled. Runtime behavior is implemented in `xe_ggtt.c`.

## Dependencies
It includes `xe_ggtt_types.h` and forward-declares DRM printer/exec, BO, and tile types. PCI-IOV functions are conditionally declared under `CONFIG_PCI_IOV`.

## Integration points
Callers allocate one GGTT per tile, insert BOs or custom transformed nodes, restore mappings after suspend, inspect holes for diagnostics, and save/load VF PTEs during SR-IOV operations.

## Risks
The API exposes both node-level and BO-level mapping operations; callers must pair insertion/removal correctly and respect locking/lifetime assumptions. Conditional PCI-IOV prototypes require matching compile guards in callers.

## Test/build signals
Build coverage includes many GGTT users and both lockdep configurations. Runtime signals include successful node/BO insertion and debug dump output.
