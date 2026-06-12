# Research: sources/linux/drivers/net/ethernet/marvell/prestera/prestera_devlink.c

## Purpose

This file connects the Prestera switch driver to the kernel devlink framework. It allocates the devlink-backed `struct prestera_switch`, registers/unregisters devlink and devlink ports, exposes running firmware version through `devlink info`, and registers devlink traps for firmware CPU codes. It also bridges received trapped packets from the RX path into `devlink_trap_report()`.

## Important APIs and Data Structures

- `prestera_devlink_alloc()` and `prestera_devlink_free()` wrap `devlink_alloc()`/`devlink_free()` and make `struct prestera_switch` the devlink private object.
- `prestera_devlink_register()` and `prestera_devlink_unregister()` publish or remove the devlink instance.
- `prestera_devlink_port_register()` fills `struct devlink_port_attrs` with physical port number and switch ID, then registers `port->dl_port`.
- `prestera_devlink_traps_register()` and `prestera_devlink_traps_unregister()` own trap group/trap registration and the per-switch `sw->trap_data`.
- `prestera_devlink_trap_report()` maps a firmware CPU code to a stored devlink trap context and reports the packet with the ingress devlink port.
- `struct prestera_trap` pairs a `struct devlink_trap` descriptor with the firmware CPU code.
- `struct prestera_trap_item` stores devlink trap action and trap context returned during trap initialization.
- `struct prestera_trap_data` stores the switch pointer, allocated trap item array, and trap count.
- `prestera_trap_groups_arr` and `prestera_trap_items_arr` are the static trap metadata tables. The trap IDs include generic devlink traps and Prestera-specific driver traps such as `arp_bc`, `mac_to_me`, `rxdma_drop`, and ACL CPU codes.

## Control Flow

Switch setup calls `prestera_devlink_alloc()` before switch initialization. After subsystems are initialized, `prestera_devlink_traps_register()` allocates `sw->trap_data`, registers all trap groups, then registers each static trap descriptor. During devlink trap registration, the devlink core calls `prestera_trap_init()`, which looks up the trap by ID and stores the devlink trap context and initial action.

When a packet arrives from firmware with a CPU code, the RX/TX path can call `prestera_devlink_trap_report()`. That function finds the corresponding trap item in `sw->trap_data` and invokes `devlink_trap_report()` with the packet, trap context, and ingress `port->dl_port`. Drop counters are read through `prestera_drop_counter_get()`, which converts a devlink trap back to `struct prestera_trap` and calls `prestera_hw_cpu_code_counters_get()`.

Teardown unregisters traps in reverse by unregistering each trap, unregistering groups, and freeing `trap_items_arr` and `trap_data`. The driver does not support runtime trap action changes: `prestera_trap_action_set()` always returns `-EOPNOTSUPP`.

## Dependencies

The file depends on kernel devlink APIs from `<net/devlink.h>`, Prestera core structures from `prestera_devlink.h`, and firmware counter access from `prestera_hw.h`. It assumes `priv_to_devlink(sw)` is valid for a `struct prestera_switch` allocated through `devlink_alloc()`. It also depends on firmware CPU code stability because the static trap table hard-codes CPU code values.

## Integration Points

- Called by `prestera_main.c` during switch allocation, registration, port creation, and switch teardown.
- Uses `prestera_hw_cpu_code_counters_get()` from the hardware command layer for trap/drop packet counters.
- Stores `sw->trap_data`, which is consumed by `prestera_devlink_trap_report()`.
- Publishes `port->dl_port`, which is later associated with the netdev through `SET_NETDEV_DEVLINK_PORT()` in the main driver.
- The static trap set must remain aligned with the devlink documentation comment that says driver-specific traps must be documented under networking devlink docs.

## Risks

- The CPU code mapping is static; firmware changes can silently break trap reporting or drop counters if codes are not kept in sync.
- Trap action changes are rejected. Users or tooling expecting devlink trap policy control will get `-EOPNOTSUPP`.
- `prestera_get_trap_item_by_cpu_code()` does a linear scan; acceptable for the current static table, but it depends on `sw->trap_data` being initialized before packet reporting.
- `prestera_devlink_traps_unregister()` assumes `sw->trap_data` is valid and that registration completed far enough to initialize it.
- The trap registration loop registers one trap at a time and has rollback logic; adding new paths should preserve this partial-registration cleanup.

## Test and Build Signals

- Build coverage should compile this file with `CONFIG_NET_DEVLINK` support and all referenced devlink trap macros available.
- Runtime validation includes `devlink info` returning the firmware version, `devlink trap show` displaying the Prestera-specific traps, and `devlink trap show` counters reading through firmware without errors.
- Packet-path validation should confirm trapped packets carry the right devlink trap and ingress port.
- Error-path testing should cover trap group registration failure, individual trap registration failure, and devlink port registration failure.
