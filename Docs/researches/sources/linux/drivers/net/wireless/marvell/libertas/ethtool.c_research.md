# Research: sources/linux/drivers/net/wireless/marvell/libertas/ethtool.c

## Purpose
This file implements Libertas ethtool operations for driver information, EEPROM reads, optional mesh statistics, and Wake-on-LAN configuration.

## Important APIs/Data Structures
The exported object is `const struct ethtool_ops lbs_ethtool_ops`. Local callbacks are `lbs_ethtool_get_drvinfo`, `lbs_ethtool_get_eeprom_len`, `lbs_ethtool_get_eeprom`, `lbs_ethtool_get_wol`, and `lbs_ethtool_set_wol`. It uses `LBS_EEPROM_LEN` as a fixed 16 KiB EEPROM size and firmware command `CMD_802_11_EEPROM_ACCESS` for reads.

## Control Flow
`get_drvinfo` formats the firmware release from `priv->fwrelease` and reports driver/version strings. `get_eeprom_len` returns the fixed length. `get_eeprom` validates offset and length against total EEPROM size and firmware max read length, sends an EEPROM access command, and copies returned bytes to ethtool's buffer. WOL get maps Libertas `wol_criteria` bits to ethtool wake flags; WOL set validates unsupported flags and stores the matching firmware criteria or `EHS_REMOVE_WAKEUP` for disabled WOL.

## Dependencies
The file depends on ethtool/netdevice APIs, Libertas command helpers from `cmd.h`, driver declarations from `decl.h`, mesh ethtool helpers from `mesh.h` when mesh is enabled, and WOL criteria constants from `defs.h`.

## Integration Points
The netdev setup code assigns `lbs_ethtool_ops` to expose these callbacks. EEPROM reads go through the common command path. Host sleep code later consumes `priv->wol_criteria` when configuring wake behavior.

## Risks
EEPROM size is hard-coded for 8388-era parts and may be wrong for other hardware. WOL set only updates local criteria; applying it to firmware depends on later host sleep configuration. EEPROM reads are limited by `LBS_EEPROM_READ_LEN`, so ethtool callers requesting larger chunks receive `-EINVAL`.

## Test/Build Signals
Run `ethtool -i`, EEPROM dump reads within and beyond limits, WOL get/set for unicast/multicast/broadcast/phy combinations, WOL disable, and mesh stats queries when `CONFIG_LIBERTAS_MESH` is enabled.
