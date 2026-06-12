# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7615/pci.c

## Purpose
`pci.c` is the PCI bus glue for MT7615, MT7663, and MT7611 devices. It matches PCI ids, enables the PCI device, sets DMA/IRQ resources, selects the correct register map, invokes the common MMIO probe, and implements PCI suspend/resume and removal.

## Important APIs/Data Structures
- `mt7615_pci_device_table[]` matches MediaTek PCI device ids `0x7615`, `0x7663`, and `0x7611`.
- `mt7615_pci_probe()` enables PCI resources and calls `mt7615_mmio_probe()`.
- `mt7615_pci_remove()` unregisters the device, frees IRQ vectors, and releases managed IRQ state.
- `mt7615_pci_suspend()` and `mt7615_pci_resume()` coordinate PM, HIF suspend, NAPI/workers, DMA reset, PCI power state, and firmware ownership.
- `struct pci_driver mt7615_pci_driver` is exported for module registration from `mmio.c`.

## Control Flow
Probe enables the PCI function, maps BAR0, sets bus mastering, allocates one IRQ vector, configures a 32-bit DMA mask, disables ASPM through mt76 helper logic, selects `mt7663e_reg_map` for MT7663 and `mt7615e_reg_map` otherwise, then hands control to `mt7615_mmio_probe()`.

Suspend wakes the device through Connac PM, optionally requests firmware HIF suspend for firmware-offload devices, disables TX/RX NAPI and the TX worker, kills the IRQ tasklet, resets DMA, waits for PDMA idle, optionally enables MT7663 sleep protection, saves PCI state, moves to the target power state, and transfers control to firmware. On failure it restores NAPI and HIF suspend state.

Resume reverses ownership with `mt7615_mcu_set_drv_ctrl()`, restores PCI D0 and saved config, clears MT7663 sleep protection, checks whether PDMA rings look reset, reenables workers/NAPI, schedules pollers, and clears HIF suspend if needed.

## Dependencies
- Includes Linux PCI APIs plus `mt7615.h` and `mcu.h`.
- Depends on MMIO registration in `mmio.c`, DMA/reset helpers in `pci_mac.c` and DMA code, and Connac PM/MCU suspend helpers.
- Uses register definitions from `regs.h` through `mt7615.h`.

## Integration Points
- `mmio.c` registers and unregisters `mt7615_pci_driver`.
- PM paths integrate with `mt76_connac_pm_wake()`, `mt76_connac_mcu_set_hif_suspend()`, and MT7615 MCU ownership functions.
- Removal uses `mt7615_unregister_device()` from `pci_init.c`.

## Risks
- Power management ordering is fragile: firmware ownership should be changed only after PCI state and DMA/NAPI are quiesced or restored as appropriate.
- `pdev->irq` after vector allocation assumes the core maps the chosen vector as expected.
- MT7663-specific PDMA sleep protection timeout returns `-EIO`; missing restore steps could leave NAPI disabled.
- Resume detects but does not fully reinitialize a reset PDMA engine in this file; higher layers must tolerate or address that condition.

## Test/Build Signals
- Build with `CONFIG_PM` enabled and disabled to cover conditional PM callbacks.
- Runtime probe should bind all listed PCI ids and print the ASIC revision through the common MMIO path.
- Suspend/resume tests should include MT7663 and non-MT7663 hardware, firmware-offload enabled/disabled, active traffic, and wake-capable PCI states.
