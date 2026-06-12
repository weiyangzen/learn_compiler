# Research: sources/linux/net/lapb/lapb_iface.c

## Purpose
This file provides the public LAPB interface, connection control entry points, callback dispatch to upper layers, per-device control block registration, and netdevice event handling.

## Important APIs/data structures
The global `lapb_list` tracks `struct lapb_cb` instances by `struct net_device`, protected by `lapb_list_lock`. Each control block owns write and acknowledgment queues, T1/T2 timers, mode/window parameters, state, counters, callbacks, a spinlock, and a refcount. Exported APIs include `lapb_register()`, `lapb_unregister()`, `lapb_getparms()`, `lapb_setparms()`, `lapb_connect_request()`, `lapb_disconnect_request()`, `lapb_data_request()`, and `lapb_data_received()`.

## Control flow
Registration rejects duplicate devices, allocates a zeroed control block, initializes queues/timers/default parameters, inserts it in the global list, and starts T1. Data and control requests look up the control block by device, lock it, validate state, and call state-machine helpers such as `lapb_establish_data_link()`, `lapb_kick()`, or `lapb_data_input()`. Unregister waits for transient references, stops timers, clears queues, synchronizes timer deletion, removes the block from the list, and drops references. The netdevice notifier reacts to carrier and up/down events by starting connection establishment, disconnecting, or resetting state and queues.

## Dependencies
This file depends on `<net/lapb.h>` for protocol state, constants, callbacks, and helper prototypes. It uses skb queues, timers, netdevice notifiers, ARPHRD_X25 device typing, spinlocks, rwlocks, refcounts, and module init/exit.

## Integration points
Device drivers register LAPB callbacks for connect/disconnect indication and confirmation, data indication, and data transmit. The LAPB input, output, subroutine, and timer files provide the internal helpers invoked here. Netdevice events integrate LAPB link state with interface carrier transitions.

## Risks
Unregister concurrency is sensitive: the code waits for refcounts and synchronizes timers while holding list-level write locking. Callbacks can consume or drop skbs, so ownership must remain clear. Parameter updates only allow mode/window changes in disconnected state; relaxing that could corrupt sequence state. The notifier only handles `init_net` and `ARPHRD_X25`, which is intentional but limits namespace/device coverage.

## Test/build signals
Runtime tests should register and unregister a device, reject duplicate registration, set/get parameters, connect and disconnect from each state, queue data only in connected states, inject received frames, and simulate netdevice up/down/carrier events. Build signals include exported LAPB symbols resolving for consumers.
