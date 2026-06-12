# Research: sources/linux/include/net/rtnh.h

## Purpose
This small header provides inline helpers for safely walking and inspecting `struct rtnexthop` arrays embedded in rtnetlink route attributes.

## Important APIs/data structures
- `rtnh_ok()` validates that a nexthop record fits inside the remaining byte count and has at least the fixed header length.
- `rtnh_next()` advances to the next aligned nexthop and decrements the caller's remaining byte count.
- `rtnh_attrs()` returns the first nested `nlattr` after the fixed nexthop header.
- `rtnh_attrlen()` returns the attribute payload length for a nexthop.

## Control flow
Route parsers are expected to loop over a byte range with `rtnh_ok()`, consume or parse attributes from `rtnh_attrs()`, and advance with `rtnh_next()`. The helpers rely on `NLA_ALIGN()` so the cursor remains netlink-aligned.

## Dependencies
The header includes `<linux/rtnetlink.h>` for `struct rtnexthop` and `<net/netlink.h>` for netlink alignment and attribute types.

## Integration points
It integrates with multipath route parsing and dumping code that receives nexthop data from rtnetlink. `rtnh_attrs()` bridges the route nexthop header format to generic netlink attribute parsers.

## Risks
The helpers trust callers to maintain the `remaining` counter and to call `rtnh_ok()` before dereferencing. `rtnh_attrlen()` can underflow if used on an invalid record, so validation order matters.

## Test/build signals
Build coverage comes from route code including the header. Runtime test signals are multipath route add/dump paths with valid, truncated, and attribute-bearing nexthops.
