# Research: sources/linux/include/uapi/linux/ethtool.h

## Purpose
This header defines the legacy ioctl UAPI for querying and configuring Ethernet device settings through ethtool. It covers link modes, driver information, Wake-on-LAN, coalescing, rings, channels, pause, EEPROM, module data, statistics, tests, RX flow steering, RSS, offload features, timestamping, FEC, and link settings.

## Important APIs/data structures
The file exports many request structures with a leading `cmd` field, including `ethtool_cmd`, `ethtool_drvinfo`, `ethtool_wolinfo`, `ethtool_value`, `ethtool_tunable`, `ethtool_regs`, `ethtool_eeprom`, `ethtool_eee`, `ethtool_modinfo`, `ethtool_coalesce`, `ethtool_ringparam`, `ethtool_channels`, `ethtool_pauseparam`, string/stat/test containers, RX classification and RSS structures, flash and dump structures, feature blocks, timestamp info, per-queue operation, FEC parameters, and `ethtool_link_settings`.

Command constants run from deprecated `ETHTOOL_GSET`/`ETHTOOL_SSET` through driver info, register/EEPROM access, WOL, message level, autoneg restart, link, coalescing, rings, pause, offload toggles, self-test, strings, statistics, private flags, RX hash and classification, firmware flash, dump, timestamping, module EEPROM, EEE, tunables, PHY stats, per-queue options, link settings, PHY tunables, and FEC settings. Link mode bit indices define a large bitmap of Ethernet speeds, media, pause, and FEC capabilities, while legacy `SUPPORTED_*` and `ADVERTISED_*` masks only cover bits up to 31.

## Control flow
Userspace usually opens a socket and passes an `ifreq` containing a pointer to one of these ethtool structures to the network device ioctl path. The `cmd` field selects the operation; some operations first query lengths or counts, then allocate a larger structure with trailing arrays for strings, stats, RSS keys, or link-mode masks. Modern link settings use `ETHTOOL_GLINKSETTINGS` with a negative/positive `link_mode_masks_nwords` negotiation pattern before reading or setting bitmaps.

## Dependencies
The header includes `linux/const.h`, `linux/typelimits.h`, `linux/types.h`, and `linux/if_ether.h`. It is intentionally written so structures have the same layout for 32-bit and 64-bit userland.

## Integration points
It integrates with network drivers, PHY drivers, MDIO, firmware flashing, hardware timestamping, RSS, RXNFC, offload feature negotiation, and user tools such as `ethtool`. Many newer ethtool operations also have netlink equivalents, but this header remains the ioctl ABI contract.

## Risks
Reserved fields must be zeroed because they may gain future meaning. Several APIs are deprecated or compatibility-only, especially `ethtool_cmd` and legacy link masks. Many structures contain variable-length trailing data, so callers must negotiate lengths and allocate correctly. Some commands can change device state, flash firmware, reset hardware, or expose EEPROM/register data, requiring privilege and careful validation.

## Test/build signals
Build tests should compile userspace clients on 32-bit and 64-bit targets and verify structure sizes and offsets. Runtime tests should query driver info, link status, link settings, strings/stat counts, offload features, RSS configuration, and FEC parameters on a harmless interface, while destructive commands such as flash or reset should be isolated or mocked.
