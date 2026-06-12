# Research: sources/linux/drivers/net/ethernet/sfc/siena/ethtool.c

## Purpose
`ethtool.c` defines Siena-specific `struct ethtool_ops` and implements operations that are close to hardware or netdevice configuration: LED identification, register dumps, IRQ coalescing, ring sizing, Wake-on-LAN, FEC stats, timestamp info, and dispatch to common ethtool helpers.

## Important APIs/data structures
The exported object is `const struct ethtool_ops efx_siena_ethtool_ops`. Local handlers include `efx_ethtool_phys_id()`, `efx_ethtool_get_regs_len()`, `efx_ethtool_get_regs()`, `efx_ethtool_get_coalesce()`, `efx_ethtool_set_coalesce()`, `efx_ethtool_get_ringparam()`, `efx_ethtool_set_ringparam()`, WOL getters/setters, FEC stats, and timestamp info.

The handlers operate on `struct efx_nic`, `struct ethtool_coalesce`, `struct ethtool_ringparam`, `struct ethtool_regs`, `struct ethtool_wolinfo`, and callback tables in `efx->type`.

## Control flow
The ethtool ops table maps kernel ethtool callbacks to a mixture of local functions and shared helpers from `ethtool_common.c`. Coalescing get reads driver IRQ moderation state; set resolves standard versus legacy `*_irq` fields, applies shared-channel constraints through `efx_siena_init_irq_moderation()`, then pushes moderation to each channel. Ringparam set validates RX/TX limits and delegates live queue reallocation to `efx_siena_realloc_channels()`.

LED identification maps ethtool identify states to MCDI LED modes. Register dump returns hardware revision and calls NIC register helpers. Timestamp info, WOL, FEC, RSS, RX NFC, self-test, stats, link settings, module EEPROM, and reset are delegated to common helpers or NIC-type hooks.

## Dependencies
This file depends on `net_driver.h`, `workarounds.h`, `selftest.h`, `efx.h`, `efx_channels.h`, RX/TX common helpers, `ethtool_common.h`, `filter.h`, and `nic.h`, plus Linux ethtool/netdevice/RTNL APIs.

## Integration points
`efx.c` assigns `net_dev->ethtool_ops = &efx_siena_ethtool_ops` during netdevice registration. Common ethtool helper functions implement most user-visible diagnostics, stats, filters, RSS, reset, and link settings. Channel code handles ring reallocation and IRQ moderation push.

## Risks
IRQ moderation semantics must remain compatible with older documentation that used `*_irq` fields. Shared RX/TX channels reject distinct moderation values unless RX is allowed to override unchanged TX settings. Ring resize is disruptive and depends on channel reallocation rollback. Many ethtool ops directly call NIC-type callbacks and assume they are valid for Siena devices.

## Test/build signals
Runtime signals include `ethtool -c/-C` coalescing, `ethtool -g/-G` ring sizing, `ethtool -d` register dumps, `ethtool -p` LED identify, WOL get/set, timestamp info, FEC stats, and all common ethtool features exposed through the ops table.
