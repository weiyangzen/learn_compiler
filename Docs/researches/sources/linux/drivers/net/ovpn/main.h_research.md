# Research: sources/linux/drivers/net/ovpn/main.h

## Purpose
This header exposes the minimal ovpn netdevice type-checking API.

## Important APIs/Data Structures
It declares `ovpn_dev_is_valid(const struct net_device *dev)`, which identifies whether a netdevice is backed by ovpn netdevice ops.

## Control Flow
The header has no runtime flow. Callers pass a netdevice pointer to `ovpn_dev_is_valid` before treating its private data as `struct ovpn_priv`.

## Dependencies
It depends on `struct net_device` being visible to including files. The implementation lives in `main.c`.

## Integration Points
Generic netlink handlers, socket code, or peer management can include this header to validate user-provided ifindexes before accessing ovpn-private state.

## Risks
The predicate is only as stable as the private `ovpn_netdev_ops` identity in `main.c`; alternate wrappers or future ops replacement would need updates.

## Test/Build Signals
Build should verify all users see the declaration. Runtime tests should pass ovpn and non-ovpn devices through netlink control paths and confirm non-ovpn devices are rejected.
