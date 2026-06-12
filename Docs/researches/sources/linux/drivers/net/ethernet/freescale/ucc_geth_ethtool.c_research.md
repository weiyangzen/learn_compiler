# Research: sources/linux/drivers/net/ethernet/freescale/ucc_geth_ethtool.c

## Purpose
Provides the ethtool operations for the UCC GETH netdev. It reports driver information, dumps registers, gets/sets link settings and pause parameters through phylink, manages ring sizes while stopped, exposes hardware/firmware statistics, controls message level, and supports Wake-on-LAN when PM is enabled.

## Important APIs/Data Structures
- `hw_stat_gstrings`, `tx_fw_stat_gstrings`, and `rx_fw_stat_gstrings` define ethtool statistic names.
- `uec_ethtool_ops` is the `struct ethtool_ops` installed by `uec_set_ethtool_ops()`.
- `uec_get_ethtool_stats()` reads counters from `ugeth->ug_regs`, `p_tx_fw_statistics_pram`, and `p_rx_fw_statistics_pram`.
- `uec_get_ksettings()`/`uec_set_ksettings()` and pause/WoL helpers delegate PHY-facing operations to phylink.

## Control Flow
`uec_set_ethtool_ops()` attaches the static ops table to a netdev during probe. Link setting requests are forwarded to phylink. Ring parameter reads expose queue 0 values only; writes validate minimum/alignment requirements and refuse changes while the interface is running. Statistics count/string/data callbacks include only groups enabled in `ug_info->statisticsMode`. PM builds wire WoL reads/writes through phylink first, then fall back to MAC magic-packet support when QE remains alive during sleep.

## Dependencies
Depends on `ucc_geth.h`, Linux ethtool/netdevice/PHY/phylink APIs, big-endian MMIO reads, and optional PM helpers such as `qe_alive_during_sleep()` and `device_set_wakeup_enable()`.

## Integration Points
Called from `ucc_geth_probe()` via `uec_set_ethtool_ops()`. It reads and mutates `struct ucc_geth_private` and `struct ucc_geth_info` owned by the main driver, so its ring, pause, WoL, message-level, and statistics changes feed directly into open/startup/link configuration.

## Risks
The file documents and implements only first-queue ring control even though the hardware structures support multiple queues. `uec_set_ringparam()` updates configuration but requires a manual reopen to allocate new rings. Statistic string counts must stay aligned with the fields read from hardware and firmware PRAM layouts. WoL behavior splits responsibility between PHY and MAC, so unsupported non-magic WoL options must be rejected correctly.

## Test/Build Signals
Build should validate current ethtool callback signatures, including `kernel_ethtool_ringparam` and `netlink_ext_ack`. Runtime signals are `ethtool -i`, register dumps of `sizeof(struct ucc_geth)`, ring-size validation failures/success while down, phylink link-setting changes, pause parameter changes reflected in `ug_info`, statistics count/string/data consistency, and PM builds exposing working WoL policy.
