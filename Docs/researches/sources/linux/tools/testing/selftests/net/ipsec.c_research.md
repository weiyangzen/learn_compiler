# Research: sources/linux/tools/testing/selftests/net/ipsec.c

## Purpose
This large selftest exercises IPv4 XFRM/IPsec tunnel state, policy, SPI allocation, acquire/expire notifications, SPD info attributes, and 32-bit/64-bit UABI-sensitive netlink structures. It can run multiple parallel child/grandchild namespace pairs.

## Important APIs and Data Structures
Namespace FDs track parent, child A, and child B. `struct xfrm_desc` describes a test type, XFRM protocol, algorithms, and ICV length. `struct test_desc` is the control pipe protocol between child and grandchild, and `struct test_result` reports outcomes to the parent. Netlink helpers pack route attributes, create veths, assign addresses, add routes, and construct XFRM state/policy messages. Algorithm lists cover AH auth algorithms, IPComp compression, and ESP auth/encryption combinations.

## Control Flow
`main()` parses optional process count, opens packet-mode pipes, creates namespaces, opens route netlink, starts per-index child pairs, writes a generated test plan, closes the plan pipe, collects result records, waits for children, and exits pass/fail. Each child reads `xfrm_desc` items, coordinates with its grandchild over a socketpair, first verifies UDP ping without XFRM, installs policies and states on both sides, verifies tunnel ping, deletes state, cleans policy, and writes a result. Compatibility tests separately cover SPI allocation, acquire monitoring, state expiration, policy expiration, and SPD threshold attributes.

## Dependencies
It depends on root privileges, `unshare()` and `setns()`, route and XFRM netlink protocols, veth devices, IPv4 routing, UDP sockets, mmap-shared payload buffers, Linux XFRM UAPI headers, crypto algorithm availability, and kselftest output helpers.

## Integration Points
This is a standalone kselftest binary for the kernel XFRM subsystem. It directly validates netlink ABI behavior and data-plane tunnel operation without relying on external `ip xfrm` commands.

## Risks
The test mutates namespaces and XFRM state heavily and uses multiple processes with pipe/socket protocols; partial failures can cascade into cleanup failures. Algorithm availability is kernel-config dependent. Random keys and randomized payloads help coverage but can complicate reproduction. Parallel mode increases route/veth namespace stress.

## Test/Build Signals
Build requires Linux XFRM, rtnetlink, and kselftest headers. Runtime uses kselftest result lines for each descriptor; skip occurs when namespaces, pipes, page size, or netlink sockets cannot be initialized. Any failed result or abnormal child exit makes the final exit fail.
