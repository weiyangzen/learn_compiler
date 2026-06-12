# Research: sources/linux/net/netfilter/nfnetlink_acct.c

## Purpose
`nfnetlink_acct.c` implements named netfilter accounting objects. Userspace can create, replace, dump, zero, and delete counters with optional packet or byte quotas. Other kernel users can find an account object, update packet/byte totals, and query over-quota state.

## Important APIs/Data Structures
- `struct nf_acct` stores atomic packet/byte counters, flags, refcount, RCU list node, name, and optional quota data.
- `struct nfnl_acct_net` owns the per-net account list.
- `nfnl_acct_find_get()`, `nfnl_acct_put()`, `nfnl_acct_update()`, and `nfnl_acct_overquota()` are exported.
- `nfnl_acct_cb[]` registers NEW, GET, GET_CTRZERO, and DEL callbacks under `NFNL_SUBSYS_ACCT`.

## Control Flow
NEW validates the name, flags, quota attributes, and create/replace semantics. Replacement resets counters and overquota state. GET either starts a dump with optional flag filter or unicasts a single object. GET_CTRZERO shares the GET path but atomically exchanges counters to zero before reporting. DEL removes one object or attempts to flush all objects, failing busy entries whose refcount is not one.

## Dependencies
The module depends on nfnetlink, pernet storage, RCU lists, atomic64 counters, refcounting, and quota multicast group `NFNLGRP_ACCT_QUOTA`.

## Integration Points
Objects are exposed through `NFNL_SUBSYS_ACCT`. Kernel nftables/accounting expressions can hold references through the exported find/put/update APIs. Overquota transitions send broadcast notifications using `nfnetlink_broadcast()`.

## Risks
Quota flags are mutually exclusive for packet versus byte quota. Deletion intentionally fails when external users hold references. Counter zeroing and overquota flag clearing require ordering around atomic operations. The pernet exit path removes all objects and relies on RCU freeing for readers.

## Test/Build Signals
Build should expose `MODULE_ALIAS_NFNL_SUBSYS(NFNL_SUBSYS_ACCT)` and exported symbols. Runtime checks include create/replace/delete, dump filters, counter zeroing, quota threshold crossing exactly once per quota epoch, and busy deletion with active references.
