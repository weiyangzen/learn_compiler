# Research: sources/linux/drivers/net/ethernet/marvell/prestera/prestera_devlink.h

## Purpose

This header exposes the Prestera devlink integration API to the rest of the driver. It declares allocation, registration, per-port registration, trap reporting, and trap lifecycle functions implemented by `prestera_devlink.c`.

## Important APIs and Data Structures

- `prestera_devlink_alloc(struct prestera_device *dev)` returns a `struct prestera_switch *` allocated as the private object of a devlink instance.
- `prestera_devlink_free(struct prestera_switch *sw)` releases the devlink allocation.
- `prestera_devlink_register()` and `prestera_devlink_unregister()` publish and withdraw the devlink instance.
- `prestera_devlink_port_register()` and `prestera_devlink_port_unregister()` manage the devlink port embedded in each Prestera port.
- `prestera_devlink_trap_report()` reports a trapped packet using a firmware CPU code.
- `prestera_devlink_traps_register()` and `prestera_devlink_traps_unregister()` manage devlink trap groups and traps.

## Control Flow

The main switch registration path calls the allocation function first, stores the returned switch in `dev->priv`, initializes switch subsystems, then registers devlink and each devlink port. Teardown performs the inverse sequence: unregister devlink, destroy ports and traps, then free the devlink-backed switch object.

Packet receive code can include this header to report trapped packets after parsing DSA metadata and resolving the ingress port. The trap report entry point expects that trap registration already initialized `sw->trap_data`.

## Dependencies

The header includes `prestera.h`, so all declarations rely on core Prestera types such as `struct prestera_device`, `struct prestera_switch`, and `struct prestera_port`. It also uses `struct sk_buff` and `u8` through included kernel headers reached from `prestera.h`.

## Integration Points

- Used by `prestera_main.c` for switch and port lifecycle.
- Used by RX/TX code to report trapped packets to devlink.
- Paired with hardware trap counter support in `prestera_hw.c`.

## Risks

- The header exposes raw lifecycle functions. Call ordering is important: trap reporting before trap registration or after trap unregister would dereference uninitialized or freed switch trap data in the implementation.
- Because `prestera_devlink_alloc()` returns the switch object, code that treats switch allocation and devlink allocation as separate resources can easily leak or double-free if teardown order changes.

## Test and Build Signals

- Build signal is successful compilation of files that include this header and link against `prestera_devlink.c`.
- Lifecycle testing should verify switch probe and remove paths call the declared functions in matched order.
- Packet tests should verify that trap reporting declarations are available to the RX path without circular include issues.
