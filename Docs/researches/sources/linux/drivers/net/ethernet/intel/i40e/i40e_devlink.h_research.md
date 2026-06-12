# Research: sources/linux/drivers/net/ethernet/intel/i40e/i40e_devlink.h

## Purpose
`i40e_devlink.h` declares the i40e devlink lifecycle and port-management APIs used by the rest of the driver. It keeps devlink integration behind a small header so probe/remove code can allocate PF state, register/unregister devlink, and create/destroy the physical devlink port.

## Important APIs and Data Structures
- Forward-declares `struct i40e_pf`.
- Declares `i40e_alloc_pf` and `i40e_free_pf` for devlink-backed PF allocation.
- Declares `i40e_devlink_register` and `i40e_devlink_unregister` for devlink instance lifecycle.
- Declares `i40e_devlink_create_port` and `i40e_devlink_destroy_port` for physical devlink port lifecycle.

## Control Flow
- This header has no executable control flow.
- The intended order is allocate PF, initialize PF/device state, register devlink, create port, and then unwind in reverse order during removal or failure cleanup.

## Dependencies
- Includes `<linux/device.h>` for `struct device`.
- The implementation depends on `<net/devlink.h>`, but this header hides those details from many consumers.

## Integration Points
- Used by PCI probe/remove and initialization paths that manage PF memory and devlink registration.
- The allocation API implies `struct i40e_pf` is stored as devlink private data, so consumers must free it through `i40e_free_pf` rather than a generic allocator.
- Port lifecycle declarations pair with `pf->devlink_port` in the PF structure.

## Risks
- Incorrect lifecycle ordering can leak devlink resources or unregister ports/params after backing PF state is gone.
- Because the header does not expose devlink internals, callers must respect the implementation contract that PF memory ownership belongs to devlink.
- Any future API additions should preserve clear reverse-order cleanup semantics.

## Test/Build Signals
- Compile checks validate that all probe/remove users see consistent prototypes.
- Runtime signals are successful devlink registration, visible devlink ports, and clean unload/probe-failure cleanup without warnings.
