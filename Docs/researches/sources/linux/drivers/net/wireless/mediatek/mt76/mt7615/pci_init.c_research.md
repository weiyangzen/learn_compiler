# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7615/pci_init.c

## Purpose
`pci_init.c` implements device registration and teardown for MMIO/PCI-style MT7615 devices after bus probing has succeeded. It initializes EEPROM, DMA, global WCID state, firmware work, thermal/debugfs support, LEDs, optional DBDC/ext phy, and clean unregister sequencing.

## Important APIs/Data Structures
- `mt7615_pci_init_work()` asynchronously initializes MCU firmware, retrying `-EAGAIN` up to ten times, then calls `mt7615_init_work()`.
- `mt7615_init_hardware()` clears interrupt state, initializes EEPROM, applies MT7663 RGU reset, initializes DMA, sets initialized state, and allocates global WCID 0.
- `mt7615_register_device()` initializes core device state and registers with mt76/mac80211.
- `mt7615_unregister_device()` tears down ext phy, unregisters mt76, exits MCU, releases TX tokens, cleans DMA, disables tasklet, and frees the mt76 device.

## Control Flow
Registration begins with `mt7615_init_device()` and reset work initialization. LED callbacks are installed if enabled. The MT7622 WMAC helper is called to locate infracfg when applicable. Hardware initialization then prepares interrupts, EEPROM, DMA, and global WCID state. After `mt76_register_device()`, thermal support is initialized, MCU work is queued, TX power tables are initialized for both bands, optional DBDC ext phy is registered, and debugfs is initialized.

Unregister waits for MCU initialization state, unregisters ext phy and the mt76 device, exits MCU only if it was running, returns tokens, cleans DMA, disables tasklet, and frees the device.

## Dependencies
- Includes `mt7615.h`, `mac.h`, and `eeprom.h`.
- Uses workqueues, mt76 WCID allocation, RCU assignment, LED support, thermal/debugfs hooks, and firmware init helpers.
- Relies on register definitions for interrupt and MT7663 CIRQ reset.

## Integration Points
- Called by `mt7615_mmio_probe()` after IRQ setup.
- `mt7615_pci_init_work()` hands off to MCU code and then common post-firmware initialization.
- `mt7615_unregister_device()` is used by PCI and platform remove paths.
- Global WCID allocation supports management/beacon frames and TX paths in `pci_mac.c`.

## Risks
- MCU firmware init is asynchronous; consumers must tolerate `MT76_STATE_MCU_RUNNING` not being set immediately after registration.
- Global WCID allocation assumes WCID 0 is available. Any earlier allocation would cause `-ENOSPC`.
- Teardown must distinguish initialized hardware from partially failed probe states; missing checks could double-free or leak DMA queues.
- Retry handling for `-EAGAIN` is fixed at about two seconds and may be insufficient for slow firmware boot scenarios.

## Test/Build Signals
- Probe should allocate global WCID 0, register mac80211, initialize thermal/debugfs, and queue MCU work.
- Failure-injection tests around EEPROM, DMA, thermal, and ext phy registration should verify clean unwind.
- Unload/reload should not leak tokens, work items, tasklets, or DMA rings.
