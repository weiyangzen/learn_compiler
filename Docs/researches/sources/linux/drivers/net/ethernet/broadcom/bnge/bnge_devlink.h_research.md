# Research: sources/linux/drivers/net/ethernet/broadcom/bnge/bnge_devlink.h

## Purpose
This header declares BNGE's small devlink interface: version classification and lifecycle functions for allocating, registering, unregistering, and freeing the devlink-backed device state.

## Important APIs/Data Structures
- `enum bnge_dl_version_type` classifies devlink version fields as fixed, running, or stored.
- `bnge_devlink_alloc()` creates devlink storage and returns `struct bnge_dev`.
- `bnge_devlink_register()` and `bnge_devlink_unregister()` expose or remove the devlink instance.
- `bnge_devlink_free()` releases devlink storage.

## Control Flow
The header has no standalone runtime flow. `bnge_core.c` calls allocation during PCI probe before HWRM setup, registers devlink after firmware registration, unregisters it during remove/error unwind, and frees it near the end of cleanup.

## Dependencies
- References `struct bnge_dev` and `struct pci_dev`, which are supplied by includers.
- Implemented by `bnge_devlink.c`.

## Integration Points
- Defines the devlink lifecycle boundary between PCI core code and devlink-specific reporting code.
- The allocation function is also the allocation point for BNGE private device state because `struct bnge_dev` is stored as devlink private data.

## Risks
- Call ordering is important: freeing devlink storage invalidates `struct bnge_dev`.
- Devlink registration must happen only after enough firmware and identity fields are initialized for info reporting.

## Test/Build Signals
- Compile-time coverage comes from `bnge_core.c` and `bnge_devlink.c`.
- Runtime validation includes successful PCI probe, visible devlink device, valid `info_get` response, and clean unregister/free during remove.
