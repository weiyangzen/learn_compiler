# Research: sources/linux/net/netfilter/nfnetlink_cthelper.c

## Purpose
`nfnetlink_cthelper.c` lets userspace define conntrack helpers that can queue helper traffic to userspace and manage expectation policies. It registers helpers with conntrack, exports helper metadata through nfnetlink, and cleans up all userspace helpers at module exit.

## Important APIs/Data Structures
- `struct nfnl_cthelper` wraps `struct nf_conntrack_helper` for list ownership.
- `nfnl_userspace_cthelper()` is the helper callback that queues traffic to `helper->queue_num` with queue bypass.
- Tuple parsing uses `NFCTH_TUPLE_L3PROTONUM` and `NFCTH_TUPLE_L4PROTONUM`.
- Expectation policies use nested `struct nf_conntrack_expect_policy` arrays.
- `nfnl_cthelper_cb[]` exposes NEW, GET, and DEL through `NFNL_SUBSYS_CTHELPER`.

## Control Flow
NEW requires `CAP_NET_ADMIN`, a name, and tuple. It searches existing userspace helpers by name and tuple, then either creates a new helper with policy/private-data metadata or updates policy, queue number, data length, and configured status. GET dumps all userspace helpers or returns one matching name/tuple. DEL filters by name and/or tuple and unregisters helpers only when their refcount can be decremented from one.

## Dependencies
The file depends on nfnetlink, conntrack helper registration, conntrack expectations, conntrack event/cache structures, netlink policy parsing, and capability checks.

## Integration Points
Created helpers plug into conntrack via `nf_conntrack_helper_register()`. Their `from_nlattr` and `to_nlattr` callbacks transfer helper private data in conntrack netlink messages. Packet queuing integrates with nfnetlink queue through the verdict returned by `nfnl_userspace_cthelper()`.

## Risks
Expectation policy updates require the same policy class count and matching policy names to avoid changing helper shape underneath users. Private data length cannot change after creation. The helper path accepts traffic if a userspace helper is not yet configured, avoiding accidental traffic blocking. Delete can return busy when helper references remain.

## Test/Build Signals
Runtime coverage should include creating helpers, duplicate/exclusive behavior, policy validation, enabling/disabling status, queue number updates, dump filtering, and deletion while helper references are active. Build coverage depends on conntrack helper and expectation infrastructure.
