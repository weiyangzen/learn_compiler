# Research: sources/linux/drivers/net/ethernet/sfc/ethtool_common.c

## Purpose

This file implements shared ethtool helper operations for the non-Falcon Solarflare/SFC network driver path. It covers driver information, message level control, self-tests, pause parameters, statistic string/data generation, link settings, FEC settings, RX flow classification, RSS/RXFH operations including custom contexts, reset dispatch, and module EEPROM/info access.

## Important APIs/data structures

- `struct efx_sw_stat_desc` describes software statistics by exported name, source object (`nic`, `channel`, or `tx_queue`), byte offset, and reader callback.
- `EFX_ETHTOOL_STAT()` and the `EFX_ETHTOOL_*_STAT()` wrappers build type-checked statistic descriptors for fields in `struct efx_nic`, `struct efx_channel`, and `struct efx_tx_queue`.
- Public ethtool entry points include `efx_ethtool_get_drvinfo()`, `efx_ethtool_self_test()`, `efx_ethtool_get_sset_count()`, `efx_ethtool_get_strings()`, `efx_ethtool_get_stats()`, `efx_ethtool_get/set_link_ksettings()`, `efx_ethtool_get/set_fecparam()`, `efx_ethtool_get/set_rxnfc()`, `efx_ethtool_get/set_rxfh()`, RXFH context create/modify/remove helpers, and module EEPROM/info functions.
- RX classification translates between ethtool `struct ethtool_rx_flow_spec` and driver `struct efx_filter_spec`, using full-mask constants for IPv4, IPv6, protocol, ports, EtherType, and MAC I/G matching.
- RSS context handling uses `struct efx_rss_context_priv`, ethtool context storage, Toeplitz hash selection, default indir tables, and driver type hooks.

## Control flow

Self-test flow allocates `struct efx_self_tests`, verifies the NIC is active, opens the netdev temporarily if needed, runs `efx_selftest()`, closes the device if it was opened by the test, then fills ethtool data through `efx_ethtool_fill_self_tests()`. The fill helper is deliberately shared by count, string, and result paths to keep test ordering consistent.

Statistic flow first asks the NIC type to describe/update hardware stats, then appends software aggregate stats and per-queue packet counters, and finally PTP stats. Software stat reads are protected by `stats_lock`; per-queue packet counters are collected after releasing that lock.

Pause, link, FEC, EEPROM, and module info flows serialize through `mac_lock` and then call MCDI/port helpers. Flow-control updates validate unsupported TX-only pause, reject autonegotiated pause when advertising is disabled, update advertised pause bits, optionally reconfigure the port, and reconfigure the MAC.

RXNFC flow reads and writes manual-priority filters. Get paths decode existing `efx_filter_spec` objects into ethtool flow specs; set paths validate exact masks and unsupported extensions, initialize a driver RX filter, map drop/ring/RSS targets, then insert or remove the filter.

## Dependencies

The file depends on Linux networking and ethtool types plus local SFC headers: `net_driver.h`, `mcdi.h`, `nic.h`, `selftest.h`, `rx_common.h`, `ethtool_common.h`, and `mcdi_port_common.h`. It also depends heavily on `struct efx_nic_type` callbacks such as `describe_stats`, `update_stats`, `rx_pull_rss_config`, `rx_push_rss_config`, `rx_push_rss_context_config`, `map_reset_flags`, and optional flow-control preparation.

## Integration points

This file is intended to be wired into an ethtool operations table elsewhere in the SFC driver. It integrates with the MCDI PHY/port layer for firmware version, link settings, FEC, port reconfigure, module EEPROM, and module info. It integrates with filter infrastructure for RX classifier rules and with RSS context support for ethtool RXFH operations. It also integrates with PTP stats and XDP TX queues when present.

## Risks

- Statistic descriptor offsets rely on matching the exact target structure field types; structure changes can silently affect ethtool output if descriptors are not updated.
- RX flow classification only supports exact masks for selected fields. Partial masks, unsupported extensions, or unsupported flow types fail with `-EINVAL`.
- Some stats are read under `stats_lock` while per-queue counters are read later, so one ethtool stats snapshot is not globally atomic.
- RSS context operations depend on optional NIC type callbacks. Missing context support returns `-EOPNOTSUPP`.
- The self-test path may temporarily open a down interface, so failures in `dev_open()` or device state transitions surface through ethtool test flags.

## Test/build signals

The file should compile only when its declared helpers match prototypes in `ethtool_common.h` and the included driver structures provide all referenced fields and callbacks. Useful validation signals are kernel build coverage for the SFC driver, ethtool `-S`, `--show-priv-flags` style stats count/string consistency via `ETH_SS_STATS`, ethtool self-test count/string/result alignment through `ETH_SS_TEST`, link/FEC setting operations under RTNL, and RXNFC/RXFH commands that exercise filter insertion, deletion, RSS key/indir reads, and custom RSS contexts.
