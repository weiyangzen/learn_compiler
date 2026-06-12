# Research: sources/linux/drivers/net/ethernet/sfc/falcon/ethtool.c

## Purpose

This file implements the Falcon-specific `struct ethtool_ops` table and all associated ethtool handlers. It provides user-facing diagnostics and controls for device identification, link settings, registers, message level, self-tests, statistics, autonegotiation restart, IRQ coalescing, ring sizes, pause parameters, wake-on-LAN, reset, RX flow classification, RSS indirection, hash fields, and module EEPROM/info access.

## Important APIs/data structures

- `struct ef4_sw_stat_desc` and descriptor macros define exported software statistics aggregated from `struct ef4_nic`, `struct ef4_channel`, and `struct ef4_tx_queue`.
- `ef4_ethtool_ops` is the exported operation table assigned to Falcon netdevs in `efx.c`.
- Self-test helpers `ef4_fill_test()`, `ef4_fill_loopback_test()`, and `ef4_ethtool_fill_self_tests()` produce consistent test counts, strings, and result arrays.
- RX classifier helpers translate between `struct ethtool_rx_flow_spec` and `struct ef4_filter_spec` for TCP/UDP IPv4, TCP/UDP IPv6, user IPv4/IPv6, and Ethernet filters.
- Coalescing handlers use `ef4_get_irq_moderation()` and `ef4_init_irq_moderation()`; ring handlers use `ef4_realloc_channels()`.

## Control flow

The ethtool table maps kernel ethtool calls to local static functions. Driver info and registers query NIC metadata and hardware register snapshots. Self-test flow allocates a test result structure, ensures the interface is up for RX buffers and interrupts, runs `ef4_selftest()`, and fills result data.

Stats flow asks the NIC type for hardware stats, appends software aggregate stats, and then appends per-TX-channel and per-RX-channel packet counts. Coalescing get/set flows translate ethtool fields into Falcon's per-channel IRQ moderation model and push the new moderation to each channel. Ringparam set validates unsupported ring types and queue bounds, then reallocates channels with rollback handled in `efx.c`.

RXNFC get paths report filter table limits and decode manual filters. Set paths validate exact masks and unsupported extensions, initialize a filter with scatter/drop/ring destination, then insert or remove it. RSS operations expose Falcon B0 RSS indirection where supported, use Toeplitz as the hash function, and reject RSS key changes.

## Dependencies

The file depends on Linux netdevice, ethtool, rtnetlink, IP protocol, and MDIO helpers. Local dependencies include `net_driver.h`, `workarounds.h`, `selftest.h`, `efx.h`, `filter.h`, and `nic.h`. It relies on `efx->type` callbacks for LED control, register access, stats, WOL, reset mapping, RSS push, and hardware revision information, and on `efx->phy_op` for link settings, reconfiguration, module EEPROM, and module info.

## Integration points

`ef4_ethtool_ops` is consumed by `ef4_register_netdev()` in `efx.c`. The handlers integrate with Falcon self-test code, NIC register/stat callbacks, PHY operations, filter table APIs, IRQ moderation helpers, channel reallocation, WOL support, and RSS configuration. The RX classifier behavior mirrors the filter semantics exposed by `filter.h` and NIC type implementations.

## Risks

- The stats string count, string generation, and data generation must stay in identical order; this file uses shared fill/describe helpers to reduce that risk.
- Coalescing semantics are constrained by shared RX/TX channels unless separate TX channels are enabled; invalid combinations return `-EINVAL`.
- Ring resize stops and reallocates channels, so failures exercise complex rollback paths outside this file.
- RX classifier support is exact-mask only and rejects unsupported extensions; user expectations from generic ethtool may exceed Falcon hardware support.
- RSS behavior differs by NIC revision; Falcon revisions before B0 report no indirection table support.

## Test/build signals

Build validation should confirm `ef4_ethtool_ops` matches current kernel ethtool callback signatures and links with `efx.c`. Runtime signals include `ethtool -i`, register dumps, `ethtool -S`, offline/online self-tests, `ethtool -c/-C`, `ethtool -g/-G`, pause changes, WOL get/set, reset requests, RXNFC rule insert/delete/list, RSS indir get/set on supported revisions, and module EEPROM/info reads on PHYs that implement those operations.
