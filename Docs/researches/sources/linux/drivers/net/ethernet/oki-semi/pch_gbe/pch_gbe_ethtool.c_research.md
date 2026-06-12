# Research: sources/linux/drivers/net/ethernet/oki-semi/pch_gbe/pch_gbe_ethtool.c

## Purpose
`pch_gbe_ethtool.c` implements ethtool support for the PCH Gigabit Ethernet driver. It exposes link settings, driver/register information, Wake-on-LAN controls, ring sizing, pause parameters, string sets, and driver statistics.

## Important APIs/Data Structures
`struct pch_gbe_stats` maps stat names to offsets in `struct pch_gbe_hw_stats`, and `pch_gbe_gstrings_stats` defines the exported statistic names. `PCH_GBE_REGS_LEN` combines MAC register count with `PCH_GBE_PHY_REGS_LEN` for register dumps. The file installs `pch_gbe_ethtool_ops` via `pch_gbe_set_ethtool_ops`.

Important callbacks include `pch_gbe_get_link_ksettings`, `pch_gbe_set_link_ksettings`, `pch_gbe_get_regs`, `pch_gbe_get_wol`, `pch_gbe_set_wol`, `pch_gbe_nway_reset`, `pch_gbe_get_ringparam`, `pch_gbe_set_ringparam`, `pch_gbe_get_pauseparam`, `pch_gbe_set_pauseparam`, `pch_gbe_get_strings`, `pch_gbe_get_ethtool_stats`, and `pch_gbe_get_sset_count`.

## Control Flow
Link settings are translated between ethtool link mode APIs and the driver's `mii_if_info`/PHY advertisement state. Setting link parameters updates speed, duplex, autonegotiation, and restarts PHY negotiation as needed. Register dumps copy MAC MMIO registers and PHY registers into the ethtool buffer. Ring parameter changes validate descriptor counts, align them to descriptor multiples, and reinitialize the device if it is running. Pause parameter changes update MAC flow-control mode and apply it through `pch_gbe_mac_force_mac_fc`.

## Dependencies
This file depends on `pch_gbe.h`, `pch_gbe_phy.h`, ethtool APIs, MII helper functions, PHY register constants, spinlock protection through `adapter->ethtool_lock`, and cross-file functions such as `pch_gbe_down`, `pch_gbe_up`, `pch_gbe_reset`, `pch_gbe_setup_*_resources`, `pch_gbe_free_*_resources`, and `pch_gbe_update_stats`.

## Integration Points
The only externally called function in this file is `pch_gbe_set_ethtool_ops`, called from probe in `pch_gbe_main.c`. The callbacks inspect and mutate shared adapter, ring, MAC, PHY, WOL, and stats state. They also trigger device reset/reinitialization when ethtool changes require ring or flow-control reconfiguration.

## Risks
Changing ring sizes on a running interface tears the device down and brings it back up, so error rollback must preserve old rings and counts. Register dumps read hardware directly and may be sensitive to device power or reset state. WOL configuration is tied to driver wake event bit masks and hardware address masks. Link settings rely on legacy MII helpers as well as newer ethtool link mode conversion, which can be easy to desynchronize.

## Test/Build Signals
Build signals include successful compilation against current ethtool callback signatures. Runtime signals include `ethtool -i`, `ethtool -S`, `ethtool -d`, `ethtool -g/-G`, `ethtool -a/-A`, `ethtool -s`, and WOL get/set behaving consistently. Regression tests should verify that ring resizing while down and while up both preserve operation, and that unsupported WOL or link modes return clear errors.
