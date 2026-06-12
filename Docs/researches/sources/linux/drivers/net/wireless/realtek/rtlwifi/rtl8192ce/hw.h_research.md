# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/hw.h

## Purpose
This header declares the RTL8192CE hardware-control API consumed by the module registration layer and other device files. It also provides a small helper for mapping 2.4 GHz channels into tx-power channel groups.

## Important APIs/Data Structures
`rtl92c_get_chnl_group` maps channels below 3 to group 0, channels below 9 to group 1, and higher channels to group 2. The public prototypes cover hardware register access, EEPROM reading, interrupt recognition, hardware init/disable/suspend/resume, network type, BSSID checks, QoS, beacon configuration, interrupt masks, rate table updates, channel access, GPIO radio checks, hardware security, key programming, and Bluetooth coexistence setup.

## Control Flow
The header has no runtime flow. It describes the callbacks that `sw.c` installs into `rtl_hal_ops` and that rtlwifi core calls during probe, open, configuration changes, association, encryption setup, interrupt handling, power management, and device removal.

## Dependencies
The declarations depend on mac80211 types such as `struct ieee80211_hw`, `struct ieee80211_sta`, and `enum nl80211_iftype`, plus rtlwifi types like `struct rtl_int`. Consumers must include the surrounding rtlwifi headers first.

## Integration Points
`sw.c` is the main consumer because it binds these functions to the core driver operations table. `phy_common.c` and `rf.c` indirectly interact with this API through `rtlpriv->cfg->ops` during hardware setup and power changes. Bluetooth helpers are called from `sw.c` initialization and `hw.c` hardware setup.

## Risks
Prototype drift between this header and `hw.c` will break the composite module build. The inline channel-group helper assumes 2.4 GHz RTL8192CE channel grouping; extending the driver to other bands would require more than a local helper change. Most functions are hardware-side-effect APIs, so wrong callers or wrong sequencing can produce subtle device failures.

## Test/Build Signals
Successful compilation of `sw.c`, `hw.c`, and dependent files validates declarations. Runtime signals are the same as the ops exposed here: probe/init, interrupt handling, network mode changes, encryption, beaconing, and power transitions should operate without register or firmware errors.
