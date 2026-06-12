# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7996/mmio.c

## Purpose

`mmio.c` provides MT7996-family MMIO support, register address translation, WED integration, interrupt handling, and module registration glue. It adapts generic mt76 bus operations to the MT7996/MT7992/MT7990 register layout and creates the `mt7996_dev` instance used by PCI probe code.

The file also registers the primary and secondary HIF PCI drivers at module init/exit, so it is the module-level anchor for this driver subset.

## Important APIs/Data Structures

- Variant register data: `mt7996_reg_base`, `mt7996_offs`, `mt7992_offs`, `mt7990_offs`, `mt7996_reg_map`, and `mt7990_reg_map`.
- Register translation helpers: `__mt7996_reg_addr()`, `__mt7996_reg_remap_addr()`, `mt7996_reg_map_l1()`, `mt7996_reg_map_l2()`, and `mt7996_reg_map_cbtop()`.
- Bus operation wrappers: `mt7996_rr()`, `mt7996_wr()`, and `mt7996_rmw()` replace mt76 MMIO ops after `mt7996_mmio_init()`.
- Exported APIs: `mt7996_mmio_probe()`, `mt7996_mmio_wed_init()`, `mt7996_dual_hif_set_irq_mask()`, `mt7996_memcpy_fromio()`, and `mt7996_irq_handler()`.
- Interrupt tasklet: `mt7996_irq_tasklet()` masks/acks interrupts, schedules NAPI, and triggers reset on MCU command error/watchdog bits.
- WED callback: `mt7996_mmio_wed_reset()` asks firmware SER to recover from Ethernet/WED reset and waits for completion.

## Control Flow

`mt7996_mmio_probe()` allocates an mt76 device with MT7996 driver ops, calls `mt7996_mmio_init()`, installs the IRQ tasklet, disables interrupts, and returns the initialized `mt7996_dev` to PCI probe code.

`mt7996_mmio_init()` initializes generic mt76 MMIO, selects the register offset/map tables by device ID, saves the original bus ops, duplicates them, and replaces read/write/rmw with MT7996-aware wrappers. It then reads the hardware revision through the remapped register layer.

Register accesses first try static map translation through `__mt7996_reg_addr()`. If the address is outside directly mapped ranges, accesses take `dev->reg_lock`, program the appropriate HIF remap window, flush by reading the remap register, then access the remapped offset.

Interrupt handling is split between the hard IRQ and tasklet. `mt7996_irq_handler()` masks interrupt sources for primary and optional HIF2 paths, ignores interrupts before device initialization, and schedules the tasklet. `mt7996_irq_tasklet()` reads WED or raw interrupt status, disables active RX/TX MCU bits, schedules TX NAPI and RX NAPI queues, and checks MCU command error/watchdog state.

WED setup in `mt7996_mmio_wed_init()` fills `struct mtk_wed_device` WLAN fields with PCI base addresses, ring offsets, token sizes, RX buffer parameters, RRO settings, txfree routes, and callbacks. If WED attach fails, hardware RRO mode is disabled and normal IRQ/DMA paths remain available.

## Dependencies

- Includes local `mt7996.h`, `mac.h`, `mcu.h`, shared `../trace.h`, and `../dma.h`.
- Uses Linux PCI, module, rtnetlink, interrupt, tasklet, and MMIO APIs.
- Depends on mt76 core allocation, MMIO, IRQ mask, NAPI, WED, NPU, DMA, and trace helpers.
- Depends on register constants from `regs.h` through `mt7996.h`.
- Calls `mt7996_mcu_set_ser()` and `mt7996_reset()` from other MT7996 driver files.

## Integration Points

- `pci.c` calls `mt7996_mmio_probe()` after mapping BAR0 and calls `mt7996_mmio_wed_init()` for primary and optional secondary HIF PCI devices.
- `mt7996.h` inline IRQ helpers call `mt7996_dual_hif_set_irq_mask()` when a secondary HIF exists.
- MCU, MAC, DMA, and EEPROM code use `mt76_rr()`, `mt76_wr()`, `mt76_rmw()`, and `mt7996_memcpy_fromio()`, which route through this translation layer.
- WED/RRO setup interacts with DMA initialization and hardware RX offload paths through mt76 WED fields.
- Module init/exit registers and unregisters `mt7996_hif_driver` and `mt7996_pci_driver` defined in `pci.c`.

## Risks

- Remap windows are shared hardware state, so register accesses needing remap must remain serialized by `reg_lock`.
- Variant map selection is critical. Using MT7996 maps for MT7990 or wrong offset tables would read/write wrong registers.
- Interrupt mask state is shared across primary HIF, secondary HIF, and WED. Incorrect mask updates can lose RX/TX completions or create interrupt storms.
- WED setup has many ring offsets and variant-specific txfree/RRO choices; a wrong queue ID can corrupt DMA processing.
- `mt7996_irq_handler()` returns `IRQ_NONE` before initialization after masking interrupts; bring-up ordering must re-enable interrupts later.
- `wed_enable` changes runtime behavior substantially, so normal and WED paths both need coverage.

## Test/Build Signals

- Build signals include `CONFIG_NET_MEDIATEK_SOC_WED` and non-WED builds, plus optional NPU queue handling symbols.
- Probe smoke tests should show ASIC revision logging and successful `mt7996_register_device()` after PCI probe.
- Register tests should exercise direct mapped and remapped register reads/writes across MT7996, MT7992, and MT7990.
- Interrupt tests should verify TX MCU NAPI, RX queue NAPI, HIF2 interrupts, WED interrupts, and MCU watchdog reset paths.
- WED tests should cover attach success, attach fallback, reset callback timeout, RRO on/off modes, and dual-HIF queue mapping.
