# Research: sources/linux/net/netfilter/nf_conntrack_ecache.c

## Purpose
`nf_conntrack_ecache.c` implements conntrack and expectation event delivery state. It allocates per-connection event-cache extensions, reports events to registered notifiers, records missed events on congestion, and retries destroy events for entries that cannot be freed until userspace has been notified.

## Important APIs/Data Structures
`struct nf_conntrack_ecache` extensions carry event masks, cached events, missed events, timestamp data, and port IDs. Per-net event state is accessed with `nf_conn_pernet_ecache()`. The dying-list worker uses `struct nf_conntrack_net::ecache` fields: delayed work, `dying_list`, and `dying_lock`.

Exported APIs include `nf_conntrack_eventmask_report()`, `nf_ct_deliver_cached_events()`, `nf_conntrack_register_notifier()`, `nf_conntrack_unregister_notifier()`, and `nf_ct_ecache_ext_add()`. Expectation events are emitted by `nf_ct_expect_event_report()`.

## Control Flow
Event reporting first verifies the conntrack is confirmed and has an ecache extension, builds an event item, refreshes timestamps, and calls the registered notifier under RCU. If delivery fails, the event bits are merged into `e->missed`; successful redelivery clears missed bits. Cached events are delivered and cleared with `xchg()`.

Destroy-event failure causes conntrack core to move the dying conntrack to the ecache dying list. `ecache_work()` repeatedly invokes `ecache_work_evict_list()`, which attempts DESTROY event delivery, moves successfully notified entries to a temporary list, drops their final references, and reschedules immediately or after a retry delay when time or congestion limits are hit.

## Dependencies
The file depends on conntrack core, extension allocation, notifier callbacks, RCU, hlist nulls lists, delayed work, spinlocks, timestamp configuration, net namespace event sysctls, and optional ctnetlink listener detection.

## Integration Points
Conntrack core calls event-report functions for lifecycle and reply/helper events and uses `nf_conntrack_ecache_work()` when destroy delivery fails or later succeeds. Expectation management emits NEW/DESTROY expectation events through this file. Netlink conntrack registers itself as the per-net notifier.

## Risks
Notifier callbacks can fail under congestion, so missed-bit and destroy-redelivery logic must preserve ownership and avoid double-free. `nf_ct_deliver_cached_events()` can send missed events more than once by design. Event extension allocation depends on sysctl mode: disabled, enabled, or autodetect. Worker scheduling uses per-net flags and lists; teardown must cancel delayed work before freeing per-net state.

## Test/Build Signals
Build coverage is strongest with `CONFIG_NF_CONNTRACK_EVENTS` and optional timestamp support. Runtime tests should cover notifier register/unregister, event-mask filtering, missed-event accumulation and clearing, destroy-event retry under simulated notifier failure, per-net cleanup cancellation, autodetect behavior with and without listeners, and expectation event delivery under `nf_conntrack_expect_lock`.
