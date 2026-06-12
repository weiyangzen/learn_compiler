# Research: sources/linux/drivers/net/ethernet/intel/ice/devlink/devlink.h

## Purpose
This header declares the ice driver's main devlink-facing PF, VF, region, and rate-topology interfaces. It is the narrow public contract used by the rest of the ice driver to allocate devlink-backed private objects, register or unregister devlink state, manage devlink ports, expose regions, and maintain devlink-rate scheduler topology.

## Important APIs/Data Structures
- `ice_allocate_pf()` returns the PF private structure allocated as devlink private data.
- `ice_allocate_sf()` returns subfunction private data allocated behind a nested devlink instance.
- `ice_devlink_register()` and `ice_devlink_unregister()` manage the devlink instance lifecycle.
- `ice_devlink_register_params()` and `ice_devlink_unregister_params()` manage devlink parameter groups.
- `ice_devlink_create_*_port()` and `ice_devlink_destroy_*_port()` expose PF and VF devlink ports.
- `ice_devlink_init_regions()` and `ice_devlink_destroy_regions()` manage devlink memory/firmware regions.
- `ice_devlink_rate_init_tx_topology()`, `ice_tear_down_devlink_rate_tree()`, and `ice_devlink_rate_clear_tx_topology()` expose and clean Tx scheduler devlink-rate objects.

## Control Flow
This file contains declarations only. The expected flow is allocation first, then parameter and devlink registration, then port/region creation as the PF and VFs are initialized. Shutdown reverses this by unregistering ports, regions, parameters, rate trees, and finally devlink.

## Dependencies
The header forward-declares or references `struct ice_pf`, `struct ice_sf_priv`, `struct ice_vf`, `struct ice_vsi`, and `struct devlink`. Implementations live primarily in `devlink.c` and `port.c`, with scheduler integration depending on VSI and Tx topology state.

## Integration Points
Other ice subsystems use this header to avoid including implementation files. PF allocation and lifecycle code call the registration APIs, SR-IOV code calls VF port helpers, flash/NVM diagnostics use region helpers, and scheduler/VF/SF setup calls the rate topology helpers.

## Risks
The header is a shared lifecycle contract: mismatched call order, missed unregister calls, or use without the devlink lock where required by implementations can leak devlink objects or leave stale rate/port state.

## Test/Build Signals
Compile-time signals are unresolved prototype or type errors in callers. Runtime signals are successful PF devlink registration, visible PF/VF ports, visible devlink parameters and regions, and clean teardown without devlink warnings.
