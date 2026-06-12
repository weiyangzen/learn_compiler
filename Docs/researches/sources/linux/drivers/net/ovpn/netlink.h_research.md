# Research: sources/linux/drivers/net/ovpn/netlink.h

## Purpose
This header exposes the small internal netlink API used by the ovpn module outside `netlink.c`.

## Important APIs/Data Structures
- `ovpn_nl_register()` registers the ovpn generic-netlink family.
- `ovpn_nl_unregister()` unregisters it.
- `ovpn_nl_peer_del_notify()` sends peer deletion notifications.
- `ovpn_nl_peer_float_notify()` reports a transport endpoint float.
- `ovpn_nl_key_swap_notify()` asks userspace to renew an unusable primary key.

## Control Flow
The header has no runtime control flow. It declares initialization/teardown hooks and event-notification functions that are called from module startup/shutdown and peer/crypto paths.

## Dependencies
The prototypes require `struct ovpn_peer`, `struct sockaddr_storage`, and `u8` definitions to be visible to includers. The implementation depends on generic netlink and the ovpn generated family.

## Integration Points
`peer.c` uses the peer notification functions when peers are deleted or float to a new endpoint. Crypto-related code can use `ovpn_nl_key_swap_notify()` to signal rekey pressure. The main module setup code should call the register/unregister functions.

## Risks
Because this header does not include all type declarations itself, includers must provide the needed networking type definitions before use. Prototype drift from `netlink.c` would produce compile failures and break module initialization or event delivery.

## Test/Build Signals
Build success confirms that all includers see compatible type declarations. Runtime signals are successful generic-netlink family registration and visible multicast notifications during peer delete, float, and rekey paths.
