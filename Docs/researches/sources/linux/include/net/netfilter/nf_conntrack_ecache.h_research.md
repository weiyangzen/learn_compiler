# Research: sources/linux/include/net/netfilter/nf_conntrack_ecache.h

## Purpose
This header defines conntrack event-cache support for delivering connection and expectation events to registered notifiers.

## Important APIs and Data Structures
`enum nf_ct_ecache_state`, `struct nf_conntrack_ecache`, `struct nf_ct_event`, `struct nf_exp_event`, and `struct nf_ct_event_notifier` model cached event masks and notifier callbacks. Helpers find/add event extensions, cache/report event masks, deliver cached events, report expectation events, run per-net ecache work, initialize/finalize pernet state, and check delayed-work status. Disabled stubs return no-op behavior.

## Control Flow
Conntrack code caches event bits in the extension as state changes, then delivers them through the per-net notifier when appropriate. Expectation events use a parallel event structure. Ecache work handles retry or cleanup states depending on notifier availability.

## Dependencies
It depends on conntrack extensions, expectations, net namespaces, notifier callbacks, GFP allocation, and conditional `CONFIG_NF_CONNTRACK_EVENTS`.

## Integration Points
It integrates conntrack with ctnetlink/event listeners and expectation reporting.

## Risks
Events can be missed or duplicated if masks are updated incorrectly. Notifier registration lifetime and per-net delayed work must be synchronized with namespace cleanup.

## Test and Build Signals
Build signals include events enabled and disabled configs. Runtime signals include ctnetlink receiving new/destroy/update events, expectation events delivered, and no pending delayed work after pernet fini.
