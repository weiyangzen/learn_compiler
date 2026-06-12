# Research: sources/linux/net/batman-adv/netlink.h

## Purpose
`netlink.h` declares the public generic netlink interface used by batman-adv subsystems. It exposes registration, object lookup helpers for dump callbacks, throughput-meter notification, and the generic netlink family object.

## Important APIs and Data Structures
- `batadv_netlink_register()` and `batadv_netlink_unregister()` manage the generic netlink family lifecycle.
- `batadv_netlink_get_meshif()` resolves the mesh device from a netlink dump callback and returns it with a device reference.
- `batadv_netlink_get_hardif()` resolves a hard interface from dump callback attributes and returns it with a batman-adv hardif reference.
- `batadv_netlink_tpmeter_notify()` emits asynchronous tp-meter result notifications.
- `batadv_netlink_family` is exported for message construction by modules such as multicast.

## Control Flow
- This header has no runtime control flow, but its declared lookup helpers establish ownership rules: successful callers must release returned mesh devices with `dev_put()` and hard interfaces with `batadv_hardif_put()`.
- Notification users construct or contribute generic netlink messages through the exported family object.

## Dependencies
- Includes `main.h`, Linux netlink headers, and type definitions.
- Depends on `struct batadv_priv`, `struct batadv_hard_iface`, `struct net_device`, and `struct netlink_callback`.

## Integration Points
- `main.c` uses the register/unregister functions at module load/unload.
- `originator.c`, `multicast.c`, and other dump providers use mesh/hardif lookup helpers to validate dump requests.
- `tp_meter` code can report completion through `batadv_netlink_tpmeter_notify()`.
- Multicast netlink dump entries use `batadv_netlink_family` to build family-specific messages.

## Risks
- The header exposes reference-bearing helper APIs; misuse by dump providers can leak references or use freed devices.
- Since `batadv_netlink_family` is external, callers must only use it after registration and before unregister.
- Changes to helper semantics need coordinated updates across multiple dump providers.

## Test and Build Signals
- Build validation ensures external dump providers and notification code have matching prototypes.
- Runtime validation should exercise netlink dumps with valid and invalid mesh/hardif attributes and confirm references are released on success and error paths.
