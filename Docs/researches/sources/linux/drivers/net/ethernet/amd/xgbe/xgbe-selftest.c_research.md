# Research: sources/linux/drivers/net/ethernet/amd/xgbe/xgbe-selftest.c

## Purpose
This file implements ethtool offline self-tests for XGBE. It sends synthetic packets through MAC or PHY loopback, validates returned packets, and reports tests for MAC loopback, PHY loopback, split-header reception, and jumbo frames.

## Important APIs and Data Structures
- `struct xgbe_test` names a test, selects loopback mode, and points to the test function.
- `xgbe_selftests[]` defines the four reported tests.
- `xgbe_selftest_run()` is the ethtool entry point.
- `__xgbe_test_loopback()` creates a net selftest packet, registers a packet handler, transmits with `dev_direct_xmit()`, and waits for completion.
- `xgbe_test_loopback_validate()` validates Ethernet/IP/TCP/UDP headers and the net selftest magic/id.

## Control Flow
`xgbe_selftest_run()` rejects non-offline tests and no-carrier state, waits briefly for queues to drain, then runs each test. Before each test it enables PHY loopback when available or MAC loopback as fallback according to the test definition. It records each result in the ethtool buffer, marks overall failure for errors other than `-EOPNOTSUPP`, and disables the loopback mode afterward.

Loopback tests allocate a private packet-test context, install a packet type handler for IP packets on the target netdev, build a synthetic skb with `net_test_get_skb()`, transmit it, and wait for the receive-side validator to set `ok` and complete. Split-header testing verifies the `rx_split_header_packets` counter increments for both UDP and TCP packets. Jumbo testing sends a packet sized from `pdata->rx_buf_size`.

## Dependencies
The file depends on Linux net selftest helpers, skb manipulation, packet handlers, CRC/checksum-related networking headers, phylib loopback, and XGBE MAC loopback helpers. It also uses `pdata->ext_stats` and runtime flags such as `pdata->sph`.

## Integration Points
- Exposed through `xgbe-ethtool.c` via `.self_test`, `ETH_SS_TEST` strings, and self-test count callbacks.
- Uses PHY loopback through `dev->phydev` for external PHY cases.
- Uses MAC loopback helpers supplied elsewhere in the driver for internal loopback.
- Results are surfaced directly to users through `ethtool -t`.

## Risks
Tests require offline mode and carrier, which may surprise users on disconnected links. Packet validation assumes the net selftest packet format and linearizes/unshares skbs in atomic context. PHY loopback may be unsupported for some PHYs, causing fallback or `-EOPNOTSUPP`. The split-header test depends on live statistics increments and can fail if SPH is disabled or if packet routing through loopback does not exercise the expected Rx path.

## Test and Build Signals
Build signals include availability of `<net/selftests.h>` and phylib loopback APIs. Runtime validation includes `ethtool -t <dev> offline` on MAC-only and external-PHY systems, checking per-test result codes, confirming MAC loopback enable/disable restores normal traffic, verifying SPH counter increments, and validating jumbo test behavior for configured Rx buffer sizes.
