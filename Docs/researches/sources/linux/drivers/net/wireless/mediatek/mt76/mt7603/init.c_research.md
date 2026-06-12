# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7603/init.c

## Purpose
This file performs MT7603 hardware bring-up and device registration. It defines chip driver ops, initializes PSE scheduling, MAC/PHY defaults, register remapping wrappers, LEDs, regulatory callbacks, TX power limits, and mac80211 registration.

## Important APIs/Data Structures
- `mt7603_drv_ops` connects common mt76 callbacks to MT7603 TX, RX, station, survey, and channel functions.
- `mt7603_init_hardware()` sequences EEPROM, DMA, firmware, scheduler, PHY, and MAC initialization.
- `mt7603_dma_sched_init()`, `mt7603_phy_init()`, and `mt7603_mac_init()` program hardware defaults.
- `mt7603_rr()`, `mt7603_wr()`, and `mt7603_rmw()` wrap bus ops to remap high registers.
- `mt7603_register_device()` and `mt7603_unregister_device()` are the chipset lifecycle entry points.

## Control Flow
Registration copies the original MMIO bus ops, replaces register accessors with MT7603 remapping wrappers, initializes locks/work/tasklets and default sensitivity state, then calls `mt7603_init_hardware()`. Hardware init clears interrupts, loads EEPROM, initializes DMA, starts DMA/MAC, initializes the MCU firmware, configures scheduler/EEPROM/PHY/MAC, and returns to mac80211 registration. Unregister disables beacon tasklet, unregisters mac80211, stops MCU/DMA, and frees the mt76 device.

## Dependencies
This file depends on EEPROM, DMA, MCU, MAC, debugfs, LED, regulatory, mac80211, and register definition code. It also relies on common mt76 bus, register, and registration helpers.

## Integration Points
Bus drivers allocate `struct mt7603_dev` and call `mt7603_register_device()`. `main.c` uses `mt7603_drv_ops` callbacks, `debugfs.c` is initialized after registration, and all runtime register access flows through the remapped bus wrappers installed here.

## Risks
Initialization order is critical: EEPROM precedes power/channel programming, DMA precedes MCU firmware transfer, and register remapping must preserve the original bus ops. Failures after partial hardware init must be handled by the caller cleanup path.

## Test/Build Signals
Runtime signals include firmware load success, initialized queues, valid WTBL reset, registered wiphy, debugfs entries, functional LEDs when enabled, correct 2 GHz channel power limits, and clean unregister without pending tasklets or NAPI users.
