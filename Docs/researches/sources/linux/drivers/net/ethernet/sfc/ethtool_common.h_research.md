# Research: sources/linux/drivers/net/ethernet/sfc/ethtool_common.h

## Purpose

This header declares the shared ethtool helper interface for the SFC driver. It exposes common implementations that can be assembled into one or more `struct ethtool_ops` tables without duplicating link, statistics, pause, RSS, RX classifier, reset, and module EEPROM logic.

## Important APIs/data structures

- Driver info and debug control: `efx_ethtool_get_drvinfo()`, `efx_ethtool_get_msglevel()`, and `efx_ethtool_set_msglevel()`.
- Diagnostics and stats: `efx_ethtool_self_test()`, `efx_ethtool_fill_self_tests()`, `efx_ethtool_get_sset_count()`, `efx_ethtool_get_strings()`, and `efx_ethtool_get_stats()`.
- Link and port controls: `efx_ethtool_get_link_ksettings()`, `efx_ethtool_set_link_ksettings()`, `efx_ethtool_get_pauseparam()`, `efx_ethtool_set_pauseparam()`, `efx_ethtool_get_fecparam()`, and `efx_ethtool_set_fecparam()`.
- RX classification and RSS: `efx_ethtool_get_rxnfc()`, `efx_ethtool_set_rxnfc()`, `efx_ethtool_get_rx_ring_count()`, `efx_ethtool_get_rxfh_indir_size()`, `efx_ethtool_get_rxfh_key_size()`, `efx_ethtool_get_rxfh()`, `efx_ethtool_set_rxfh()`, `efx_ethtool_get_rxfh_fields()`, and RXFH context create/modify/remove helpers.
- Reset and module access: `efx_ethtool_reset()`, `efx_ethtool_get_module_eeprom()`, and `efx_ethtool_get_module_info()`.

## Control flow

The header itself has no executable control flow. Its role is to define the callable surface consumed by driver ethtool operation tables. The prototypes imply that callers pass Linux `net_device` objects and ethtool-specific request containers, while implementation code recovers the SFC private NIC structure and performs locking and hardware-specific dispatch.

## Dependencies

The declarations depend on kernel networking and ethtool types such as `struct net_device`, `struct ethtool_drvinfo`, `struct ethtool_test`, `struct ethtool_link_ksettings`, `struct ethtool_fecparam`, `struct ethtool_rxnfc`, `struct ethtool_rxfh_param`, `struct ethtool_rxfh_context`, `struct netlink_ext_ack`, and driver structures including `struct efx_nic` and `struct efx_self_tests`.

## Integration points

This header is the compile-time contract between `ethtool_common.c` and the SFC driver files that populate `struct ethtool_ops`. It also exposes `efx_ethtool_fill_self_tests()` for count/string/result consistency and RSS context helpers for the newer ethtool RSS context API.

## Risks

- Any prototype drift from `ethtool_common.c` or from the kernel ethtool ops signatures will break builds.
- The header does not include all type-defining headers directly, so it relies on include order from users to provide declarations for kernel and driver types.
- Because the interface is broad, changes in ethtool API signatures, especially RXFH context or netlink extension ack parameters, require coordinated updates across operation table assignments and implementations.

## Test/build signals

The primary signal is successful compilation of all SFC translation units that include this header and assign these functions into ethtool ops. Additional validation comes from exercising each ethtool operation family: stats strings/counts, self-tests, link settings, pause, FEC, RXNFC filters, RXFH key/indir/context operations, reset, and module EEPROM/info commands.
