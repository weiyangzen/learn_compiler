# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/stmmac_selftests.c

## Purpose

This file implements STMMAC ethtool offline selftests. It generates loopback traffic, validates received packets through temporary packet handlers, toggles MAC/PHY loopback, and probes hardware features such as filters, VLAN handling, RSS, flow control, TC offloads, ARP offload, jumbo frames, split header, and TBS.

## Important APIs/data structures

`struct stmmac_packet_attrs` describes generated test packets, including VLAN tags, source/destination addresses, IP/ports, expected RSS hash, queue mapping, timestamp, and source-address manipulation. `struct stmmac_test_priv` holds packet handler state and completion. `struct stmmachdr` embeds a magic/id marker in test payloads.

The `stmmac_selftests[]` table is the test registry. Public entry points are `stmmac_selftest_run()`, `stmmac_selftest_get_strings()`, and `stmmac_selftest_get_count()`.

## Control flow

Packet generation uses `stmmac_test_get_udp_skb()` or `stmmac_test_get_arp_skb()`. `__stmmac_test_loopback()` registers a packet handler unless `dont_wait` is set, transmits via `dev_direct_xmit()`, waits for completion, and returns success or timeout.

Individual tests first check capability bits or netdev state, then configure the relevant feature and validate whether a packet is received or intentionally dropped. TC-based tests synthesize `tc_cls_u32_offload` or `flow_cls_offload` objects. `stmmac_selftest_run()` requires offline mode and carrier, drains queues, selects PHY or MAC loopback per test, executes the test, records its return code, and disables loopback.

## Dependencies

The file depends on ethtool selftest APIs, PHY loopback, packet handlers, skb construction, VLAN APIs, TC/flower/gact APIs under `CONFIG_NET_CLS_ACT`, ARP helpers, PTP/TBS state, RSS configuration, and many STMMAC hardware helper callbacks.

## Integration points

Ettool code calls the three public selftest functions. The tests integrate with STMMAC TC, VLAN, RSS, loopback, MAC address filtering, MMC, EEE, flow control, ARP offload, and timestamp scheduling paths by using the same driver callbacks exposed to normal runtime paths.

## Risks

Tests are hardware- and link-dependent and intentionally require offline mode. Promiscuous mode can invalidate filter tests. Hash filtering can have false positives, so selected VLAN IDs and address collision checks try to reduce that risk. TC tests are conditional on `CONFIG_NET_CLS_ACT` and offload support. Some tests temporarily modify RSS, promiscuity, loopback, ARP offload, source-address insertion, or TBS state and must restore it on all paths.

## Test/build signals

Build coverage is controlled by STMMAC selftest configuration and optional `CONFIG_NET_CLS_ACT`. Runtime success is visible through ethtool offline test results: unsupported features return `-EOPNOTSUPP`, real failures set `ETH_TEST_FL_FAILED`, and each test's return code is stored in the ethtool buffer.
