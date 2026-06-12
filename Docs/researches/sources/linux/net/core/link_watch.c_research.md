# Research: sources/linux/net/core/link_watch.c

## Purpose
`link_watch.c` manages deferred network device link-state notifications. It coalesces carrier/dormant/testing changes, applies RFC2863 operational state policy, activates or deactivates qdiscs as needed, and rate-limits non-urgent notification work while allowing urgent up-related events to run quickly.

## Important APIs/Data Structures
Externally visible APIs in this file are `linkwatch_init_dev()`, `__linkwatch_sync_dev()`, `linkwatch_sync_dev()`, `linkwatch_run_queue()`, and exported `linkwatch_fire_event()`. Internal state includes `linkwatch_flags`, `linkwatch_nextevent`, delayed work `linkwatch_work`, global list `lweventlist`, and `lweventlist_lock`. The only flag currently defined in `enum lw_bits` is `LW_URGENT`.

Each `struct net_device` contributes `link_watch_list`, state bit `__LINK_STATE_LINKWATCH_PENDING`, and a `linkwatch_dev_tracker` reference tracker.

## Control Flow
`linkwatch_fire_event()` determines whether the event is urgent, sets the pending bit, queues the device if newly pending, and schedules delayed work. Urgent events set `LW_URGENT` and use immediate delayed-work execution; non-urgent events obey the next-event rate limit.

The worker `linkwatch_event()` takes RTNL and calls `__linkwatch_run_queue()`. That function moves the global event list to a local work list, gives urgent-only runs a larger device budget, rate-limits normal runs to roughly one per second, and processes eligible devices. For each processed device it releases the tracker under the list lock, takes the device ops lock, clears the pending bit, applies RFC2863 policy, activates or deactivates the device based on carrier, emits `netif_state_change()`, unlocks, and drops the device reference. Ineligible devices or overflow work are spliced back to the global list and rescheduled.

Sync helpers remove a specific device from the list and process it immediately, with `__linkwatch_sync_dev()` requiring the netdev ops lock already held and `linkwatch_sync_dev()` taking it internally.

## Dependencies
The file depends on netdevice carrier/dormant/testing state, qdisc activation/deactivation, RTNL, device ops locking, delayed workqueues, jiffies, spinlocks, ref tracking, LAG helpers, and `dev_get_iflink()`/peer lookup for lower-layer operational state.

## Integration Points
Drivers and core netdevice state changes call `linkwatch_fire_event()`. Device registration uses `linkwatch_init_dev()` to account for pre-registration link state. Netdevice teardown and synchronous state transitions use the sync helpers. Qdisc state changes are coordinated through `dev_activate()`, `dev_deactivate()`, and `qdisc_tx_changing()`.

## Risks
The code combines global list locking, device references, RTNL, and per-device ops locks; ordering must remain consistent. Incorrect urgent classification can either delay carrier-up recovery or flood notification work. The event budget can leave devices queued for later, so pending-bit handling must avoid losing events. `default_operstate()` has special handling for devices whose net namespace may already be freed during teardown; changing that path can introduce use-after-free risks.

## Test/Build Signals
Runtime signals include carrier state changes, qdisc activation/deactivation, and netif state notifications. Validation should cover pre-registration down/dormant/testing state, urgent up events, non-urgent rate limiting, LAG and stacked-device links, sync during unregister, queue budget exhaustion, and repeated events while pending. The exported `linkwatch_fire_event()` symbol is the primary link-time signal.
