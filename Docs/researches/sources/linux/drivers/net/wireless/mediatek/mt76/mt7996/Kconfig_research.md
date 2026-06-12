# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7996/Kconfig

## Purpose
This Kconfig file exposes build-time configuration for the MT7996 PCIe driver and optional NPU support.

## Important APIs/Data Structures
It defines `CONFIG_MT7996E` as a tristate PCIe wireless driver option and `CONFIG_MT7996_NPU` as an optional bool. `MT7996E` selects `MT76_CONNAC_LIB`, `WANT_DEV_COREDUMP`, and `RELAY`, and depends on `MAC80211` and `PCI`. `MT7996_NPU` depends on `MT7996E` and compatible `NET_AIROHA_NPU`, then selects `MT76_NPU`.

## Control Flow
No runtime control flow exists. Kconfig controls which source files and features become part of the kernel/module build.

## Dependencies
The driver requires mac80211 and PCI. Optional NPU support requires the Airoha NPU dependency to be built compatibly and selects shared mt76 NPU support.

## Integration Points
The Makefile consumes `CONFIG_MT7996E`, `CONFIG_MT7996_NPU`, and `CONFIG_DEV_COREDUMP` to include objects. Selecting `RELAY` supports firmware log relayfs code in debugfs, while `WANT_DEV_COREDUMP` enables coredump menu support.

## Risks
Dependency expressions must avoid invalid built-in/module combinations, especially for NPU. Selecting coredump/relay increases optional feature surface even when runtime knobs are unused.

## Test/Build Signals
Signals include `MT7996E=m/y` building `mt7996e`, `MT7996_NPU=y` adding NPU object support, and `CONFIG_DEV_COREDUMP` enabling coredump object inclusion through the Makefile.
