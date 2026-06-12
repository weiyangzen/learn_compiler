# Research: sources/linux/drivers/net/ethernet/renesas/rswitch_l2.h

## Purpose
`rswitch_l2.h` declares the R-Switch L2 offload helper interface used between the switch core and `rswitch_l2.c`.

## Important APIs and Data Structures
- `rswitch_update_l2_offload(struct rswitch_private *priv)` recomputes learning and forwarding offload state for all ports.
- `rswitch_register_notifiers(void)` registers netdevice and switchdev notifier blocks.
- `rswitch_unregister_notifiers(void)` unregisters those notifier blocks.
- The only data type referenced directly is `struct rswitch_private`, defined in `rswitch.h`.

## Control Flow
The intended flow is that the core driver registers notifiers during initialization, calls `rswitch_update_l2_offload()` when port state changes outside notifier handling, and unregisters notifiers during teardown. The implementation handles bridge and switchdev events after registration.

## Dependencies
This header depends on `struct rswitch_private` being declared before use, normally by including `rswitch.h` first. It depends on `rswitch_l2.c` being linked into the same object as the R-Switch core, as declared by the local Makefile.

## Integration Points
The header is the compile-time boundary between `rswitch_main.c` and L2 offload support. It allows the core driver to keep notifier lifecycle and explicit offload refresh calls separate from the implementation details of bridge/STP handling.

## Risks
The header provides no stubs for configurations without L2 offload code, so Makefile composition must keep declarations and implementation together. Callers must ensure notifier registration and unregistration are balanced and that the `rswitch_private` object remains valid while notifiers can fire.

## Test and Build Signals
Build signals include successful inclusion by R-Switch core files and linkage of the three declared functions from `rswitch_l2.c`. Runtime signals include balanced notifier registration/unregistration and correct hardware offload refresh when the core calls `rswitch_update_l2_offload()`.
