# Research: sources/linux/drivers/net/wireless/ath/ath9k/pci.c

## Purpose

`pci.c` is the PCI bus frontend for ath9k. It declares supported PCI IDs and board-specific driver data flags, handles PCI probe/remove, configures DMA, MMIO, MSI/INTx IRQs, PCI cache/latency/retry settings, ASPM workarounds, EEPROM reads over PCI registers, and PCI suspend/resume behavior.

## Important APIs and Data Structures

- `ath_pci_id_table[]` maps PCI device IDs to ath9k board quirks and is exported through `MODULE_DEVICE_TABLE`.
- `ath_pci_bus_ops` supplies bus type, cache-line read, EEPROM read, and ASPM init callbacks to common init code.
- `ath_pci_probe()` is the `struct pci_driver` probe routine.
- `ath_pci_remove()` is the remove routine.
- `ath_pci_suspend()` and `ath_pci_resume()` implement PM sleep handling when configured.
- `ath_pci_init()` and `ath_pci_exit()` register and unregister the PCI driver.

## Control Flow

Probe enables the PCI device with managed PCI helpers, sets a 32-bit coherent DMA mask, fixes zero cache-line size, sets latency timer, enables bus mastering, disables the retry timeout register, maps BAR0, fills channel-context ops, allocates `ieee80211_hw`, stores PCI driver data, initializes `struct ath_softc`, optionally enables MSI, requests the IRQ using `ath_isr()`, and calls `ath9k_init_device()` with PCI bus ops. On success it stores MSI state in `ath_hw`, prints the hardware name, MMIO address, and IRQ. Failure unwinds IRQ and `ieee80211_hw`.

Remove marks the hardware unplugged unless this is module unload, calls common device teardown, frees IRQ, and frees `ieee80211_hw`.

Suspend bypasses most work if WOW is enabled; otherwise it stops BT coexistence, disables hardware, deletes sleep timer, and forces full sleep. Resume restores the retry-timeout workaround, reruns ASPM initialization, and clears `reset_power_on`.

## Dependencies

This file depends on Linux PCI, PM, module, and nl80211 headers, plus `ath9k.h`. It depends on common ath9k device init/deinit, `ath_isr()`, channel-context op filling, PCIe capability helpers, EEPROM register definitions, hardware wait helpers, ASPM power-save configuration, and BT coexistence stop logic.

## Integration Points

- `init.c` calls `ath_pci_init()` and `ath_pci_exit()` from module hooks.
- `ath9k_init_device()` consumes `ath_pci_bus_ops`.
- IRQ delivery connects PCI interrupts to `main.c` through `ath_isr()`.
- Platform/board flags from `ath_pci_id_table` are read by common init for antenna, PLL, LED, ASPM, BT diversity, and vendor card quirks.
- PCI PM hooks integrate with mac80211 WOW and common power-save state.

## Risks

- Board-specific `driver_data` flags are a compatibility surface; wrong flags can alter RF paths, PLL power save, LED polarity, ASPM, or BT antenna behavior.
- MSI enable is optional and DMI/module-param controlled; interrupt mode mismatches can break shared IRQ or MSI delivery.
- PCI retry timeout and ASPM handling use low-level config registers and must be restored after resume.
- Probe requests IRQ before full common device initialization, so early shared IRQ handling relies on invalid-state checks in `ath_isr()`.
- Remove and suspend paths must not access hardware after unplug or while WOW owns wake behavior.

## Test and Build Signals

Build coverage requires PCI support and ath9k PCI enabled. Runtime signals include successful PCI probe, BAR mapping, IRQ request, common device initialization, correct MSI/INTx logging, working EEPROM reads, no DMA mask failures, suspend/resume without retry-timeout regressions, and clean remove/unload without IRQ-after-free or MMIO access warnings.
