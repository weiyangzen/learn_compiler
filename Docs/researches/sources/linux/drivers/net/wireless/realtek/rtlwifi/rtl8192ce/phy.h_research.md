# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/phy.h

## Purpose
This header declares the RTL8192CE PHY API and local PHY constants. It overlaps with the shared RTL8192C PHY header but adds PCI-device-specific declarations for RF register writes, BB table loaders, LC calibration, bandwidth callback, and RF power state.

## Important APIs/Data Structures
Constants mirror common PHY limits: command counts, calibration register counts, EFUSE offsets, RF path maximums, tx-power caps, and path counts. Function prototypes cover BB/RF query/set, MAC/BB/RF configuration, tx-power level and dBm update, bandwidth/channel switching, IQ/LC/AP calibration, RF path switching, RF power state, scan IO commands, serial RF access, and table/page config helpers.

## Control Flow
The header itself has no runtime flow. Its declarations represent the path from hardware init through MAC/BB/RF table load, channel/bandwidth changes, transmit-power setup, calibration, and RF power management.

## Dependencies
The header depends on rtlwifi and mac80211 types being visible to includers. Several declarations are implemented in shared `rtl8192c/phy_common.c`, while RTL8192CE-specific pieces are implemented in `phy.c` and `rf.c`.

## Integration Points
`hw.c`, `rf.c`, `dm.c`, and `sw.c` include this header. `sw.c` registers many of these routines in `rtl_hal_ops`; `hw.c` invokes them in the initialization and power flows; `rf.c` implements the RF6052 transmit-power pieces declared in `rf.h` but coordinated by this PHY API.

## Risks
The duplication with `rtl8192c/phy_common.h` can drift and create confusing ownership of declarations. Function names using `rtl92c` versus `rtl92ce` signal shared versus PCI-specific implementation but are not always obvious. Changing constants in only one PHY header risks inconsistent compile-time assumptions.

## Test/Build Signals
Successful `rtl8192ce` and `rtl8192c-common` builds validate that prototypes and constants remain compatible. Runtime signals include successful channel switching, bandwidth switching, RF calibration, and RF power-state transitions.
