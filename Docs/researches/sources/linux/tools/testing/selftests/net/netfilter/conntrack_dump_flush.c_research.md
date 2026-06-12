# Research: sources/linux/tools/testing/selftests/net/netfilter/conntrack_dump_flush.c

## Purpose
`conntrack_dump_flush.c` is a kselftest harness program for ctnetlink dump and flush filtering by conntrack zone. It inserts synthetic IPv4 and IPv6 TCP conntrack entries across multiple zones, then verifies zone-specific dump and delete behavior.

## Important APIs/Data Structures
It uses libmnl with `NETLINK_NETFILTER`, `NFNL_SUBSYS_CTNETLINK`, `IPCTNL_MSG_CT_NEW`, `IPCTNL_MSG_CT_GET`, and `IPCTNL_MSG_CT_DELETE`. Helpers build nested `CTA_TUPLE_ORIG`, `CTA_TUPLE_REPLY`, `CTA_TUPLE_IP`, `CTA_TUPLE_PROTO`, `CTA_PROTOINFO_TCP`, `CTA_TIMEOUT`, and `CTA_ZONE` attributes. Constants include `TEST_ZONE_ID=123` and `NF_CT_DEFAULT_ZONE_ID=0`.

## Control Flow
The fixture opens and binds a netfilter netlink socket, checks root/zone support, inserts v4/v6 entries into test, adjacent, and default zones, and verifies the test zone reports exactly two entries. Test cases then verify dumping by zone, flushing the test zone without affecting others, and flushing the default zone without affecting non-default zones.

## Dependencies
It requires libmnl, kselftest harness headers, root privileges, conntrack netlink support, and kernel support for conntrack zones and zone filtering.

## Integration Points
`conntrack_dump_flush.sh` executes this binary in a fresh network namespace. The Makefile adds libmnl CFLAGS/LDLIBS for this target.

## Risks
The setup skips if the kernel returns more than two entries for the test zone, indicating unsupported zone filtering or stale entries. Synthetic entries may already exist from prior failed runs; `EEXIST` is treated as acceptable during insertion.

## Test/Build Signals
Kselftest harness `EXPECT_*` checks produce structured pass/fail output. Setup can `SKIP` for missing permissions or unsupported zone filtering. Successful tests return `0`.
