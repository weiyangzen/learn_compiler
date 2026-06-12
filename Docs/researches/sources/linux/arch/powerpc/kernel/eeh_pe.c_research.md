# Research: sources/linux/arch/powerpc/kernel/eeh_pe.c

## Purpose
Maintains the EEH Processing Element hierarchy: PHB roots, child PEs, associated devices, state propagation, BAR restoration, location lookup, and PCI-bus discovery.

## Important APIs/data structures
- PE allocation and hierarchy APIs: `eeh_set_pe_aux_size()`, `eeh_phb_pe_create()`, `eeh_pe_get()`, `eeh_pe_tree_insert()`, and `eeh_pe_tree_remove()`.
- Traversal helpers: `eeh_pe_next()`, `eeh_pe_traverse()`, and `eeh_pe_dev_traverse()`.
- State helpers: `eeh_wait_state()`, `eeh_pe_update_time_stamp()`, `eeh_pe_state_mark()`, `eeh_pe_mark_isolated()`, `eeh_pe_dev_mode_mark()`, and `eeh_pe_state_clear()`.
- Restore/location helpers: `eeh_pe_restore_bars()`, `eeh_pe_loc_get()`, `eeh_pe_loc_get_bus()`, `eeh_pe_bus_get()`, and `eeh_pe_bus_get_nolock()`.
- Global structures: `eeh_phb_pe` root list and optional per-PE auxiliary storage.

## Control flow
- PHB discovery creates a root PE per host bridge.
- Device probing inserts `eeh_dev` objects into an existing PE by config address or allocates a new device/VF PE under the chosen parent.
- Removal detaches devices and frees empty PEs immediately unless recovery is in progress, in which case invalid PEs are garbage-collected later.
- Isolation and clear helpers propagate PE state changes down the subtree and synchronize `pci_dev->error_state`.
- BAR restoration walks all devices and uses saved config-space images plus optional platform `restore_config()` callbacks.

## Dependencies
- Depends on PCI controller/device abstractions, OF location-code properties, platform `eeh_ops`, and the saved `config_space` state stored in `eeh_dev`.

## Integration points
- Used by `eeh.c` and `eeh_driver.c` for nearly every recovery operation.
- Supplies the structural model that ties platform PE numbers to Linux PCI buses and devices.

## Risks
- The PE tree is mutated during hotplug and recovery, so invalid/KEEP/RECOVERING state handling is essential to avoid freeing nodes during traversal.
- BAR restoration writes raw config-space values; doing that while config access is blocked or link training is incomplete can refreeze the PHB.

## Test/build signals
- Build signal is successful linkage of PE helpers across the EEH subsystem.
- Runtime signals include correct PE creation on probe, consistent location codes in logs, and successful BAR restoration and bus lookup during recovery.
