# Research: sources/linux/net/core/selftests.c

## Purpose

`selftests.c` provides a common library for generic PHY ethtool offline selftests. It can synthesize Ethernet/IPv4/UDP or TCP test packets, transmit them through a device's direct transmit path, validate packets received through loopback, and expose a fixed suite of carrier, PHY presence, PHY loopback, MTU, TCP, and bad-checksum tests.

## Important APIs and Data Structures

- `net_test_get_skb()` builds a test `sk_buff` for a `struct net_device` using `struct net_packet_attrs`.
- `struct net_packet_attrs` supplies source/destination MACs, IP addresses, ports, payload size, max frame size, TCP-vs-UDP selection, bad-checksum request, queue mapping, timeout, and receives the generated packet id.
- `struct netsfhdr` is the in-packet selftest marker containing version, magic, and id.
- `struct net_test_priv` links a packet type hook, completion, result state, double-VLAN flag, and packet attributes during loopback validation.
- Public ethtool-facing APIs are `net_selftest()`, `net_selftest_get_count()`, and `net_selftest_get_strings()`.
- `net_selftests[]` defines the ordered test list and binds display names to test functions.

## Control Flow

`net_test_get_skb()` allocates an SKB, pushes an Ethernet header, appends IPv4 and TCP or UDP headers, fills the selftest header and optional payload/padding, sets checksum metadata, optionally corrupts the TCP checksum, and returns a host packet associated with the tested device.

`__net_test_loopback()` allocates private state, registers a temporary `packet_type` hook for IPv4 packets on the device, builds a packet with `net_test_get_skb()`, sends it using `dev_direct_xmit()`, waits for completion, converts timeout or validation errors to negative errno, and removes the packet hook.

`net_test_loopback_validate()` receives looped-back packets, unshares and linearizes the SKB, checks minimum length, validates source and destination MACs when supplied, handles optional double-VLAN network-header offset, checks TCP or UDP protocol and destination port, verifies the selftest magic and id, and records success. For deliberately bad TCP checksums, it treats `CHECKSUM_UNNECESSARY` as `-EIO` because that would mean the driver claimed a bad checksum was valid.

`net_selftest()` runs only when ethtool requested offline tests. It clears the results buffer, resets the global packet id, runs each ordered test, and sets `ETH_TEST_FL_FAILED` for any error except `-EOPNOTSUPP`. The loopback enable test is intentionally before all loopback packet tests, and loopback disable is last.

## Dependencies

The file depends on PHY APIs, ethtool test structures, SKB allocation/manipulation, Ethernet/IP/TCP/UDP header helpers, checksum helpers, packet type registration, direct device transmit, completions and timeouts, netdevice carrier state, and definitions from `<net/selftests.h>`.

## Integration Points

Network drivers can call the exported selftest helpers from their ethtool self-test implementation. PHY drivers integrate through `ndev->phydev` and `phy_loopback()`. Packet delivery integrates through the packet tap path via `dev_add_pack()` and `dev_remove_pack()`. Checksum offload behavior is exercised through the SKB checksum fields and loopback receive metadata.

## Risks

The global `net_test_next_id` is reset per `net_selftest()` and is not designed for concurrent selftest runs. Header sizing and `max_size` handling must stay consistent or generated frames can have mismatched IP/UDP lengths. The validation path assumes enough linear data after `skb_linearize()` and has special handling for double VLAN only through a flag in private state. Bad-checksum interpretation depends on driver RX checksum semantics; silent hardware drops produce timeout while false `CHECKSUM_UNNECESSARY` produces `-EIO`. Loopback enable/disable ordering matters for later tests and cleanup.

## Test and Build Signals

Build signals include successful compilation as a GPL module/library with PHY, ethtool, TCP, UDP, and net selftest headers available. Runtime signals include offline ethtool selftests returning carrier and PHY presence results, successful PHY loopback for UDP/TCP/MTU-sized frames on supported devices, `-EOPNOTSUPP` on unsupported PHY loopback, timeout behavior when loopback is unavailable, and `-EIO` detection when a bad TCP checksum is incorrectly marked valid by the receive path.
