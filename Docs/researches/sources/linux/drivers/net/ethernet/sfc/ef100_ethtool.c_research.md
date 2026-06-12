# Research: sources/linux/drivers/net/ethernet/sfc/ef100_ethtool.c

## Purpose
`ef100_ethtool.c` publishes the ethtool operation table for EF100 netdevices. Most operations are delegated to shared SFC ethtool helpers, while EF100 supplies its own ring-parameter reporting for QDMA descriptor queue limits.

## Important APIs and Data Structures
- `EFX_EF100_MAX_DMAQ_SIZE` defines the reported maximum RX/TX descriptor ring size as `16384`.
- `ef100_ethtool_get_ringparam()` fills `struct ethtool_ringparam` from `efx->rxq_entries` and `efx->txq_entries`.
- `const struct ethtool_ops ef100_ethtool_ops` is the exported ethtool table used by EF100 netdevice registration.

## Control Flow
When users run ethtool operations against an EF100 netdevice, the kernel dispatches through `ef100_ethtool_ops`. Ring-parameter queries use the local helper to report max and current pending entries. Driver info, message level, pause settings, string/stat sets, self-test, link settings, FEC, RX classification/RSS contexts, module info, EEPROM access, and reset are forwarded to common SFC helpers.

## Dependencies
This file includes Linux module/netdevice headers and shared SFC headers: `net_driver.h`, `efx.h`, `mcdi_port_common.h`, `ethtool_common.h`, `ef100_ethtool.h`, and `mcdi_functions.h`. It depends on `efx_netdev_priv()` to recover `struct efx_nic` from the netdevice and on common ethtool helpers for nearly all behavior.

## Integration Points
`ef100_netdev.c` assigns `net_dev->ethtool_ops = &ef100_ethtool_ops` during netdevice registration. The stats callbacks ultimately rely on EF100 NIC-type methods in `ef100_nic.c`, including `describe_stats`, `update_stats`, `start_stats`, `pull_stats`, and `stop_stats`.

## Risks
- The max ring size is a fixed QDMA constant; if hardware limits or firmware policy vary by function, ethtool may report values the rest of the driver cannot actually allocate.
- This file reports ring sizes but does not implement `set_ringparam`, so users can observe but not tune queue depths through this table.
- Delegated common helpers assume the EF100 NIC type populated the necessary operations and state.

## Test and Build Signals
Build should resolve all delegated `efx_ethtool_*` symbols and export `ef100_ethtool_ops`. Runtime checks include `ethtool -g` showing max/current queues, `ethtool -i`, stats, FEC, RSS context operations, link settings, module EEPROM access, and reset calls behaving through the common SFC layer.
