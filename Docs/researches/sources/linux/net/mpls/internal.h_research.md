# Research: sources/linux/net/mpls/internal.h

## Purpose

`internal.h` defines the shared private data structures and helpers used by the MPLS routing, GSO, and lightweight tunnel code. It centralizes label decoding, per-device state, per-CPU statistics, packed route/nexthop layout, and exported helper prototypes.

## Important APIs/Data Structures

- `struct mpls_entry_decoded` stores a decoded shim header label, TTL, traffic class, and bottom-of-stack bit.
- `struct mpls_pcpu_stats` wraps `struct mpls_link_stats` with `u64_stats_sync` for 32-bit-safe per-CPU counters.
- `struct mpls_dev` is attached to `net_device::mpls_ptr` and carries input enablement, stats, sysctl registration, and RCU lifetime.
- `struct mpls_nh` stores nexthop device, device tracker, flags, output label stack, and a variable-length via address.
- `struct mpls_route` stores route metadata, packed nexthops, payload type, TTL propagation mode, and alive nexthop counts.
- `MPLS_NH_VIA_OFF()` and `MPLS_NH_SIZE()` define the packed memory layout for nexthops and via addresses.
- `mpls_entry_decode()`, `mpls_dev_rcu()`, and `mpls_dev_get()` are lightweight access helpers.

## Control Flow

Callers decode packet headers with `mpls_entry_decode()` before forwarding or hashing. Route construction allocates one block sized from `MPLS_NH_SIZE()` so all nexthops can be walked by `for_nexthops()` or `change_nexthops()`. Device state is accessed under RCU for packet paths and under the namespace platform mutex for protected update paths. Stats macros update the local CPU counter directly on 64-bit systems and wrap updates with `u64_stats_update_begin/end()` on 32-bit systems.

## Dependencies

The header depends on `net/mpls.h` for label and shim definitions, `net_device` lifetime APIs through stored pointers/trackers, RCU, per-CPU stats conventions, netlink attributes, and the MPLS UAPI constants consumed by the C files.

## Integration Points

`af_mpls.c` owns most implementations and exports several declared helpers. `mpls_iptunnel.c` uses `nla_get_labels()`, `nla_put_labels()`, output checks, MTU checks, stats, TTL propagation values, and `mpls_dev_rcu()`. Packet paths and sysctl/netdevice code share `struct mpls_dev` through `net_device::mpls_ptr`.

## Risks

The packed route layout relies on exact alignment of variable-length label and via fields. Incorrect `rt_nh_size` or `rt_via_offset` handling can corrupt nexthop iteration. Stats macros assume `mdev->stats` is allocated and CPU-local access is valid. RCU helpers require callers to hold the correct read-side or update-side protection. `MAX_NEW_LABELS` prevents unbounded user label arrays but still permits sizable route allocations.

## Test/Build Signals

Build coverage should include 32-bit and 64-bit stat macro variants, IPv4-only and IPv6-enabled MPLS, and users of all exported prototypes. Runtime signals include stable per-device stats under traffic, correct route dumps for single and multipath routes, and no KASAN/KCSAN findings when adding/removing routes and devices under packet load.
