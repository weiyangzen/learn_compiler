# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x0/pci.c

## Purpose
This file implements the MT76x0E PCIe driver frontend: PCI probe/remove, mac80211 operation table, PCIe hardware initialization, start/stop, suspend/resume, cleanup, device ID table, and module registration.

## Important APIs/data structures
Key internal functions are `mt76x0e_start()`, `mt76x0e_stop_hw()`, `mt76x0e_stop()`, `mt76x0e_init_hardware()`, `mt76x0e_register_device()`, `mt76x0e_probe()`, `mt76x0e_cleanup()`, `mt76x0e_remove()`, and PM callbacks. `mt76x0e_ops` maps mac80211 callbacks to common mt76x02 and mt76x0 functions. `drv_ops` inside probe configures mt76 core TX/RX behavior. The PCI device table matches MediaTek `0x7610`, `0x7630`, and `0x7650`.

## Control flow
Probe enables the PCI device, maps BAR0, sets bus mastering and 32-bit DMA, disables ASPM, allocates an mt76 device with operation tables, initializes MMIO, records ASIC revision, disables interrupts, requests IRQ, and registers the device. Registration calls PCIe hardware init, common registration, and marks the PHY initialized.

PCIe hardware init powers the chip, waits for MAC, disables DMA, initializes MCU/firmware, initializes DMA on cold boot, runs common hardware init, initializes beacon config, applies MT7610-specific coexistence/current tweaks, and sets final MAC length/config bits. Start enables MAC, performs power-on calibration, schedules MAC and calibration work, and marks running. Stop clears running and drains work/DMA/MAC. Suspend disables workers/NAPI, cleans TX/MCU queues, disables DMA/MCU, powers off chip, saves PCI state, and enters low power. Resume restores PCI state, reenables workers/NAPI, schedules NAPI, and re-runs hardware init in resume mode.

## Dependencies
The file depends on Linux PCI/module APIs, `mt76x0.h`, `mcu.h`, mt76 PCI/MMIO/DMA helpers, mt76x02 MAC/IRQ/queue helpers, and common MT76x0 init/PHY/main functions. PM sections depend on `CONFIG_PM`.

## Integration points
This is the bus-specific owner for `mt76x0e.o` from the Makefile. It exposes the module firmware requirements, wires mac80211 callbacks, and invokes common code from `init.c`, `main.c`, `phy.c`, `eeprom.c`, and PCIe firmware loading from `pci_mcu.c`.

## Risks
Probe error paths must free the mt76 device after allocation. Start/stop ordering must prevent work items from touching stopped hardware. Suspend/resume ordering is sensitive: queues, NAPI, DMA, MCU cleanup, and chip power must be sequenced correctly. The RX DMA warning text says "TX DMA did not stop" in the RX path, which can mislead diagnostics. Empty flush behavior may be acceptable but means no explicit queue draining is done for mac80211 flush requests.

## Test/build signals
Build with and without `CONFIG_PM`. Runtime signals include successful PCI probe, ASIC revision log, firmware load, IRQ operation, interface start/stop, suspend/resume, remove cleanup, and no DMA/MAC stop warnings. Device matching should bind all listed IDs when hardware is present.
