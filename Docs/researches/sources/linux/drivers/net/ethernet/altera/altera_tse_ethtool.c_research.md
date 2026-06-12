# Research: sources/linux/drivers/net/ethernet/altera/altera_tse_ethtool.c

## Purpose

This file provides ethtool operations for the Altera TSE netdev. It exposes driver identity, firmware/MAC revision, message level configuration, hardware register dumps, MAC statistics counters, link settings through phylink, and timestamp capability reporting.

## Important APIs/Data Structures

- `stat_gstrings` defines the 31 ethtool statistic names returned for `ETH_SS_STATS`.
- `tse_get_drvinfo()` reports driver name, firmware version derived from `megacore_revision`, and platform bus information.
- `tse_fill_stats()` reads MAC MIB/RMON counters from `struct altera_tse_mac` using `csrrd32()` and builds 64-bit extended counters from MSB/LSB register pairs.
- `tse_get_regs()` dumps the first 128 32-bit MAC registers and labels the layout version as `1`.
- `tse_ethtool_get_link_ksettings()` and `tse_ethtool_set_link_ksettings()` delegate link configuration to phylink.
- `altera_tse_set_ethtool_ops()` installs the file-local `struct ethtool_ops`.

## Control Flow

The netdev probe path calls `altera_tse_set_ethtool_ops()`, after which ethtool dispatches directly into this table. Stats reads are synchronous MMIO reads from the MAC register block. Link settings calls pass through to `priv->phylink`, keeping PHY and PCS policy centralized in the main driver.

## Dependencies

This file depends on Linux ethtool, netdevice, kernel, and PHY APIs plus `altera_tse.h`. It assumes `netdev_priv(dev)` is an initialized `struct altera_tse_private` with `mac_dev` and `phylink` valid while the netdev is registered.

## Integration Points

The file integrates with `altera_tse_main.c` through the `altera_tse_set_ethtool_ops()` prototype and the private state in `altera_tse.h`. It integrates with userspace through standard ethtool operations such as `-S`, `-d`, `-i`, and link setting queries.

## Risks

`TSE_STATS_LEN` must match `stat_gstrings` and every populated statistic slot. Register dumps assume 128 readable 32-bit registers from `mac_dev`; hardware variants with missing registers may produce undefined hardware behavior if reads are not tolerated. Stats are read without a snapshot mechanism, so multiword counters can race with hardware updates between MSB and LSB reads.

## Test/Build Signals

Build should validate the ethtool operation signatures against the kernel version. Runtime signals include `ethtool -i`, `ethtool -S`, `ethtool -d`, and `ethtool --show-eee`/link-settings paths not crashing and returning plausible values while the interface is registered.
