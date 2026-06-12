# Research: sources/linux/net/core/lock_debug.c

## Purpose
`lock_debug.c` installs netdevice notifier callbacks that assert expected locking for netdevice events. It is a debug enforcement layer that verifies whether events arrive under RTNL, per-net RTNL, and/or the netdevice ops lock as required.

## Important APIs/Data Structures
The exported API is `netdev_debug_event()`, exported in namespace `NETDEV_INTERNAL`. Internal registration uses `rtnl_net_debug_net_id`, per-net `struct notifier_block` storage via `net_generic()`, `rtnl_net_debug_net_ops`, and a global `rtnl_net_debug_block`.

The main control data is `enum netdev_cmd cmd = event`, allowing a switch over all handled `NETDEV_*` events without a default case.

## Control Flow
`netdev_debug_event()` extracts the device and namespace from the notifier payload, switches on the event, and asserts locks. Some events require `netdev_assert_locked(dev)` or `netdev_ops_assert_locked(dev)` before falling through to broader RTNL assertions. Most events call `ASSERT_RTNL()`. `NETDEV_CHANGENAME` uses `ASSERT_RTNL_NET(net)` because it is checked against the per-net RTNL context.

Initialization registers a per-network-namespace notifier subsystem first. For each namespace, `rtnl_net_debug_net_init()` initializes a notifier block and registers it with `register_netdevice_notifier_net()`. Exit unregisters that per-net notifier. The init function also registers the global notifier; if global registration fails, it unregisters the per-net subsystem.

## Dependencies
This file depends on netdevice notifiers, RTNL assertions, netdevice ops-lock assertions, per-net generic storage, and pernet subsystem registration. The no-default switch intentionally depends on compiler diagnostics when enum values are added without updating the switch.

## Integration Points
It hooks into the netdevice notifier chain globally and per namespace. The file does not perform device state changes; it observes notifier calls and asserts lock contracts for the rest of the network core and drivers.

## Risks
Adding a new netdevice event requires updating this switch or builds configured with strict enum switch diagnostics may fail. Incorrect assertion choice can either miss a locking bug or produce false positives in valid paths. Because the callback is installed globally and per-net, registration/unregistration ordering matters during init failure and namespace teardown.

## Test/Build Signals
The absence of a `default` case in the switch is an intentional build-time signal for new enum values. Runtime validation depends on lockdep/assertion configurations and netdevice notifier activity. Tests should trigger representative events such as register, up/down, change, XDP feature change, changename, and unregister under expected locks.
