# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7615/mmio.c

## Purpose
`mmio.c` provides the MMIO/PCI/platform-facing registration layer for MT7615-family devices. It defines chip-specific register maps, wraps mt76 bus operations with MT7615 address remapping, installs interrupt handling, calls common device registration, and registers the PCI and optional MT7622 platform drivers at module init.

## Important APIs/Data Structures
- `mt7615e_reg_map[]` and `mt7663e_reg_map[]` translate logical register base ids from `regs.h` to chip-specific MMIO windows.
- `mt7615_mmio_probe()` is the main entry point used by PCI and MT7622 platform code.
- `mt7615_irq_handler()` masks interrupts and schedules the irq tasklet after initialization.
- `mt7615_irq_tasklet()` acknowledges interrupts, schedules RX/TX NAPI, processes MCU error interrupts, and queues reset work.
- Local bus wrappers `mt7615_rr()`, `mt7615_wr()`, and `mt7615_rmw()` remap large logical addresses through `mt7615_reg_map()` before calling the original bus ops.
- Static `mt76_driver_ops` inside probe binds this bus to TX, RX, station, survey, and channel callbacks.

## Control Flow
Probe allocates copied mac80211 ops, allocates an `mt76_dev` with MT7615 private storage, initializes MMIO, records the selected register map, reads chip revision, and replaces mt76 bus ops with remapping wrappers. It disables interrupts, requests the IRQ, enables MT7663 PCI IRQ support if needed, then calls `mt7615_register_device()`.

At interrupt time, the hard IRQ masks `MT_INT_MASK_CSR` and schedules the tasklet. The tasklet reads and acknowledges `MT_INT_SOURCE_CSR`, narrows it through the active irqmask, schedules RX NAPI queues and TX NAPI for MCU TX completions, and handles MCU command/error bits. If a reset-relevant MCU status is found, it records `reset_state`, queues `reset_work`, and wakes waiters.

Module init registers the PCI driver first, then optionally registers the MT7622 WMAC platform driver. Module exit unregisters them in reverse order.

## Dependencies
- Includes `mt7615.h`, `regs.h`, `mac.h`, and the shared trace header for `trace_dev_irq`.
- Relies on `mt76_mmio_init`, `mt76_alloc_device`, `mt76_set_irq_mask`, NAPI, tasklets, and devm IRQ management.
- Calls device lifecycle functions declared in `mt7615.h`, especially `mt7615_register_device()`.

## Integration Points
- PCI probe in `pci.c` and platform probe in `soc.c` both enter through `mt7615_mmio_probe()`.
- Reset handling integrates with `mt7615_mac_reset_work()` in `pci_mac.c` through `dev->reset_work`, `reset_state`, and `reset_wait`.
- Register macros from `regs.h` assume `dev->reg_map` has been set before use.
- Driver ops bind MMIO transport to `mt7615_tx_prepare_skb()`, `mt7615_queue_rx_skb()`, station add/remove, and channel callbacks.

## Risks
- IRQ masking is delicate: failing to re-enable masked RX/TX bits can stall queues, while enabling too early can race reset.
- Register remapping must preserve direct addresses below `0x100000`; incorrect mapping can write the wrong hardware block.
- MCU error handling differs for MT7663 versus other chips; using the wrong status register or mask could miss recovery events.
- Probe error paths must free IRQs and mt76 device state exactly once.

## Test/Build Signals
- Build signals include unresolved platform/PCI symbols or register macros when Kconfig combinations change.
- Runtime probe should log the ASIC revision and register the mac80211 device.
- Interrupt/NAPI behavior can be checked through RX/TX traffic, MCU command completions, and reset recovery after firmware error injection.
- Suspend/resume and reset tests should verify that interrupt masks and NAPI scheduling recover correctly.
