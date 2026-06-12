# Research: sources/linux/include/net/selftests.h

## Purpose
This header defines shared structures and optional hooks for network device selftests that generate and validate loopback test packets through ethtool.

## Important APIs/data structures
- `struct net_packet_attrs` describes test packet addresses, ports, protocol, timeout, size limits, id, queue mapping, and checksum corruption flag.
- `struct net_test_priv` holds packet attributes, packet handler, completion, VLAN data, and success flag.
- `struct netsfhdr` is the packed test payload header with version, magic, and id.
- Constants define packet size, magic value, and loopback timeout.
- APIs include `net_test_get_skb()`, `net_selftest()`, `net_selftest_get_count()`, and `net_selftest_get_strings()`, with stubs when selftests are disabled.

## Control flow
When `CONFIG_NET_SELFTESTS` is enabled, drivers or ethtool selftest paths can request a generated skb, transmit it, match the received packet through a packet handler, complete the test, and report results/count/strings. When disabled, hooks return no tests and no skb.

## Dependencies
The header depends on ethtool and netdevice definitions, Ethernet/IP header sizing, completions, packet handlers, and sk_buffs.

## Integration points
It integrates netdevice driver diagnostics with the ethtool test interface. The packet attribute structure allows tests to exercise queue selection, VLAN, TCP/UDP-like ports, checksum faults, and size bounds.

## Risks
Generated packets must not escape as normal traffic in unsafe environments. Packet size and checksum settings must match device expectations. Stubs mean callers must tolerate zero tests and `NULL` skb when the config is disabled.

## Test/build signals
Build variants should cover `CONFIG_NET_SELFTESTS` enabled and disabled. Runtime signals include ethtool selftest execution, loopback packet receive completion, timeout handling, bad-checksum cases, and test string/count consistency.
