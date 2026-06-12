# Research: sources/linux/net/ipv4/fib_lookup.h

## Purpose

`fib_lookup.h` is the local IPv4 FIB lookup contract shared by the routing table implementation and the route semantics code. It defines the `fib_alias` node stored in trie/table alias lists, exposes the route-info creation, matching, dumping, and notification helpers implemented by `fib_semantics.c`, and provides small helpers used during lookup result assembly.

## Important APIs/Data Structures

- `struct fib_alias` represents one route alias for a prefix/table/DSCP/type combination. It links through `fa_list`, points at the shared `struct fib_info`, carries DSCP selector state, route type, table id, cached default-route selection state, offload/trap status, and an RCU head.
- `FA_S_ACCESSED` and `fib_alias_accessed()` mark aliases lazily with `READ_ONCE()`/`WRITE_ONCE()` to avoid unnecessary cacheline writes on hot lookup paths.
- Export declarations include `fib_create_info()`, `fib_release_info()`, `fib_nh_match()`, `fib_metrics_match()`, `fib_dump_info()`, `rtmsg_fib()`, and `fib_nlmsg_size()`.
- `fib_result_assign()` writes a `struct fib_result` with a selected `fib_info` and first nexthop common pointer. Its comment documents that lookup now relies on RCU instead of taking route-info references.
- `struct fib_prop` maps route types to default error and scope properties; `fib_props` is defined in `fib_semantics.c`.

## Control Flow

This header has no standalone runtime flow. It shapes control flow in the rest of the IPv4 FIB: table lookups produce or walk `fib_alias` entries, semantics code creates and releases `fib_info`, and result selection calls `fib_result_assign()` when a route candidate wins. Alias access marking is intentionally conditional so repeated lookups avoid writing `fa_state` after the first access.

## Dependencies

The header depends on Linux list and type primitives plus network types from `inet_dscp.h`, `ip_fib.h`, and `nexthop.h`. It assumes RCU-managed route lifetimes and uses `struct sk_buff`, `struct fib_config`, `struct netlink_ext_ack`, and other networking structures declared through included net headers.

## Integration Points

`fib_semantics.c` implements the exported helpers and `fib_props`. FIB table code uses `struct fib_alias` to attach route aliases to trie nodes. `fib_frontend.c` and rtnetlink paths indirectly depend on the dump and notification prototypes when routes are added, deleted, or reported to userspace. Nexthop selection code consumes `fib_result_assign()` to update the selected `fib_result` without refcount churn.

## Risks

The core risk is lifetime coupling: `fib_result_assign()` assumes callers are under appropriate RCU protection and must not outlive the selected `fib_info`. `fib_alias` fields such as offload flags and access state are touched from lookup and notification paths, so changes must preserve the existing `READ_ONCE()`/`WRITE_ONCE()` pattern. Any layout change to `fib_alias` affects the table implementation and route dump/offload status reporting.

## Test/Build Signals

Build coverage comes from IPv4 FIB compilation, especially files that include this header. Functional signals include route add/delete/list operations, route lookup behavior, multipath/default-route selection, rtnetlink route notifications, and offload status dumps. RCU/debug builds are useful for catching misuse of `fib_result` and `fib_alias` lifetime assumptions.
