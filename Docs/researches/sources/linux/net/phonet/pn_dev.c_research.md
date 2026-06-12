# Research: sources/linux/net/phonet/pn_dev.c

## Purpose

`pn_dev.c` manages Phonet per-network-namespace device state, local Phonet addresses, simple Phonet routes, netdevice notifications, and proc entries for socket/resource visibility.

## Important APIs and Data Structures

`struct phonet_net` stores a `phonet_device_list` and `struct phonet_routes`. Routes are a 64-entry RCU table keyed by the upper six bits of a Phonet address. Key APIs are `phonet_device_list()`, `phonet_device_get()`, `phonet_address_add()`, `phonet_address_del()`, `phonet_address_get()`, `phonet_address_lookup()`, `phonet_route_add()`, `phonet_route_del()`, `phonet_route_get_rcu()`, and `phonet_route_output()`.

## Control Flow

Per-net init creates `/proc/net/phonet`, initializes address and route locks, and allocates namespace-private storage. Global device init registers per-net ops, creates `/proc/net/pnresource`, registers the netdevice notifier, and installs Phonet rtnetlink handlers. Netdevice registration of `ARPHRD_PHONET` devices triggers optional autoconfiguration through a private ioctl. Unregister destroys Phonet device records, notifies address deletion, and autodeletes routes pointing to the device. Address add/del modifies per-device bitmaps. Route add/del updates the RCU route table and holds/drops netdevice refs according to caller synchronization rules.

## Dependencies

The file depends on net namespace generic storage, procfs, netdevice notifiers, rtnetlink notification functions from `pn_netlink.c`, socket seq operations from `socket.c`, RCU, spinlocks, and Phonet address helpers.

## Integration Points

`af_phonet.c` uses address lookup and route output for packet delivery. `pn_netlink.c` calls address and route mutation APIs. Netdevice events keep Phonet state aligned with device lifetime.

## Risks

RCU and device references dominate the risk. Route deletion requires callers to synchronize RCU and `dev_put()` later, while autodelete performs that internally. Source address fallback recurses to default devices and must avoid ref leaks. The source snapshot includes a duplicated `phonet_address_notify()` argument line in autoconf, suggesting this file should be compiled before relying on behavior.

## Test and Build Signals

Validation should add/delete addresses, autoconfigure `ARPHRD_PHONET` devices, add/delete routes, unregister devices with addresses/routes, inspect proc entries, and exercise route lookup from RX/TX paths. Lockdep and refcount debugging are useful for route deletion and device unregister tests.
