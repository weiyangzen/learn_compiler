# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7915/mmio.c

## Purpose

This file provides MMIO, register mapping, interrupt, WED, and module-registration glue for the MT7915 family. It selects per-chip register tables, wraps mt76 bus operations with MT7915 address remapping, initializes mt76 driver operations, handles IRQ demultiplexing into NAPI/reset paths, and registers PCI/HIF plus optional MT798x platform drivers at module load.

## Important APIs/Data Structures

- Register descriptor arrays `mt7915_reg`, `mt7916_reg`, `mt7986_reg`, `mt7915_offs`, and `mt7916_offs` provide chip-specific base addresses and register offsets consumed through `dev->reg`.
- `mt7915_reg_map`, `mt7916_reg_map`, and `mt7986_reg_map` translate high physical register windows into MMIO offsets for direct access where possible.
- `mt7915_rr()`, `mt7915_wr()`, and `mt7915_rmw()` replace the mt76 bus operations after `mt7915_mmio_init()`, adding direct-map lookup plus L1/L2 remap fallback guarded by `dev->reg_lock`.
- `mt7915_mmio_wed_init()` initializes optional MediaTek WED metadata, callback hooks, token sizes, interrupt resources, DMA device selection, and WED reset/stat handlers.
- `mt7915_dual_hif_set_irq_mask()`, `mt7915_irq_tasklet()`, and `mt7915_irq_handler()` manage interrupt masking, source acknowledgement, NAPI scheduling, and firmware-error reset triggering.
- `mt7915_mmio_probe()` allocates the mt76 device with `mt7915_ops` and a local `struct mt76_driver_ops`, initializes MMIO, and sets up the IRQ tasklet.

## Control Flow

- Probe-time setup enters `mt7915_mmio_probe()`, which calls `mt76_alloc_device()`, then `mt7915_mmio_init()`. MMIO init selects chip-specific register maps from `device_id`, stores original bus ops in `dev->bus_ops`, duplicates the bus ops, overrides read/write/rmw, records ASIC revision, and returns the initialized `mt7915_dev`.
- Address access first tries `__mt7915_reg_addr()` for direct mapped ranges. If a register is outside direct maps, `__mt7915_reg_remap_addr()` chooses L1 or L2 remapping based on physical address ranges, PCI versus SoC device type, and chip variant, then bus ops perform the access while `reg_lock` serializes remap programming.
- WED init is gated by module parameter `wed_enable` and `CONFIG_NET_MEDIATEK_SOC_WED`. On PCI it derives WPDMA physical addresses from PCI BAR resources; on platform it derives them from the memory resource. If `mtk_wed_device_attach()` succeeds, it returns `1`, updates the IRQ, and switches DMA to the WED device.
- IRQ handling first masks interrupts in the hard IRQ handler and schedules the tasklet if the device is initialized. The tasklet reads WED or MMIO interrupt sources, merges HIF2 sources when present, disables serviced RX/MCU masks, schedules TX/RX NAPI queues, and checks MCU command error/watchdog bits to initiate reset.
- Module load registers the HIF driver first, then the main PCI driver, and optionally the MT798x platform driver. Error paths unwind previously registered drivers. Module exit unregisters them in reverse order.

## Dependencies

- `mt7915.h` supplies register descriptor storage, interrupt helpers, `mt7915_ops`, exported PCI/platform driver declarations, and `mt7915_dev` state.
- `mac.h`, `mcu.h`, `../trace.h`, and `../dma.h` provide MAC TX/RX callbacks, reset/SER support, tracepoints, DMA constants, and mt76 integration.
- mt76 MMIO and device APIs provide `mt76_mmio_init()`, `mt76_alloc_device()`, NAPI arrays, IRQ mask helpers, TX/RX callbacks, and survey/channel operation glue.
- Linux kernel PCI/platform/module facilities are used for device resources, module parameters, tasklets, NAPI, DMA masks, and driver registration.
- Optional WED integration depends on MediaTek WED kernel APIs such as `mtk_wed_device_attach()`, IRQ mask/get helpers, WO RX stats, reset completion, and offload callbacks.

## Integration Points

- `pci.c` calls `mt7915_mmio_probe()` after PCI BAR mapping and calls `mt7915_mmio_wed_init()` to optionally replace the IRQ/DMA device with WED resources.
- `mt7915.h` inline IRQ helpers call `mt7915_dual_hif_set_irq_mask()` when `dev->hif2` exists, so dual-HIF devices share this file's mask synchronization.
- The mt76 driver ops installed in `mt7915_mmio_probe()` point into other driver modules for TX preparation, RX handling, station lifecycle, survey update, and channel setting.
- `mcu.c` participates in WED reset through `mt7915_mcu_set_ser()` from `mt7915_mmio_wed_reset()`.
- WED RX stats update per-WCID counters under RCU, integrating hardware offload accounting with station statistics exposed by `main.c`.

## Risks

- Register remapping is global hardware state. Concurrent remap accesses must stay serialized by `reg_lock`; missing the lock can read/write the wrong physical window.
- The direct-map tables and chip ID switch must match real hardware. A wrong map or register offset can break interrupts, firmware access, WTBL, MIB, or WFDMA setup.
- IRQ masking spans normal MMIO, WED, and optional HIF2 interrupt registers. Inconsistent masks can cause lost interrupts, interrupt storms, or unscheduled NAPI queues.
- WED init changes IRQ and DMA-device ownership. Error paths must distinguish attached WED from normal PCI IRQ-vector allocation, as `pci.c` does during cleanup.
- Module registration order matters because HIF2 companion devices need their driver registered before the main PCI probe searches for them.

## Test/Build Signals

- Build signal: `CONFIG_NET_MEDIATEK_SOC_WED` and `CONFIG_MT798X_WMAC` should both compile enabled and disabled because this file contains several guarded callback/table members.
- Probe signal: device logs an ASIC revision after `mt7915_mmio_init()` and `mt7915_mmio_probe()` returns a valid `mt7915_dev`.
- Register-access signal: firmware load, WTBL access, MIB reads, and interrupt handling validate direct and remapped register paths.
- IRQ signal: TX-done and all RX queues should schedule the expected NAPI instances; MCU command error/watchdog bits should enter reset handling.
- WED signal: enabling `wed_enable` should attach WED when supported, use WED IRQ masking, update RX stats, and complete WED reset without timeout.
