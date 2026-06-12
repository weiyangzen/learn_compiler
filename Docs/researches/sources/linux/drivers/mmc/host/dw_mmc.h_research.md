# Research: sources/linux/drivers/mmc/host/dw_mmc.h

## Purpose
This header is the internal contract for the Synopsys DesignWare MMC host driver family. It defines the shared controller state, register offsets, interrupt bits, command/data state machine values, DMA abstractions, FIFO helpers, and variant callback table consumed by the core DesignWare MMC implementation and platform glue drivers.

## Important APIs/Data Structures
- `enum dw_mci_state`, event IDs, `enum dw_mci_cookie`, and transfer-mode constants model request progress, deferred bottom-half events, DMA mapping ownership, and PIO/IDMAC/EDMAC selection.
- `struct dw_mci` is the central host object, containing MMIO bases, request/command/data pointers, state, locks, timers, clocks, reset control, DMA state, FIFO access callbacks, slot/card flags, and variant/private data.
- `struct dw_mci_dma_ops` abstracts internal and external DMA setup, start, completion, stop, cleanup, and exit.
- Register and bit definitions cover command launch, response/data interrupts, FIFO thresholds, timeout registers, card type, UHS/DDR configuration, IDMAC status, 64-bit IDMAC layout, and reset control.
- Public declarations include `dw_mci_alloc_host()`, `dw_mci_probe()`, `dw_mci_remove()`, runtime PM helpers, and `struct dw_mci_drv_data` variant hooks.

## Control Flow
The header describes a core flow where an MMC request moves through command, data, busy, stop, error, and voltage-switch states while the IRQ handler records events and a workqueue bottom half advances `host->state`. PIO paths use `sg_miter` and `push_data`/`pull_data`; DMA paths go through `dw_mci_dma_ops`. Variant drivers can participate during probe and I/O setup through `dw_mci_drv_data` callbacks for init, DT parsing, IOS changes, tuning, voltage switch, timeouts, and hardware reset.

## Dependencies
- Linux MMC core types, DMA engine, scatterlist, reset, fault injection, hrtimer, interrupt, and workqueue APIs.
- Platform glue drivers are expected to include this header and supply clocks, reset, MMIO resources, and optional `dw_mci_drv_data`.
- Register access uses relaxed MMIO helpers and raw FIFO access helpers with special 64-bit FIFO fallback helpers for 32-bit split access.

## Integration Points
- The core DesignWare MMC implementation owns the actual request machine but depends on this header for all state layout and register constants.
- Platform implementations such as PCI, Exynos, StarFive, BlueField, and other DesignWare glue drivers attach variant callbacks through `struct dw_mci_drv_data`.
- MMC core integration flows through `struct mmc_host`, request/data/command objects, card flags, tuning phase maps, runtime PM, and DMA mapping cookies.

## Risks
- `struct dw_mci` has many lock-sensitive fields; the documented ordering between IRQ updates, `pending_events`, status snapshots, and workqueue processing is critical to avoid lost completions or stale error status.
- Several register bits are overloaded or version-specific, including voltage switch sharing an interrupt bit and 32-bit versus 64-bit IDMAC register layouts.
- FIFO endianness and split 64-bit FIFO access helpers are easy to misuse on variants with nonstandard FIFO width.
- Any layout change can break platform glue code because this is a shared internal header, not a narrow exported API.

## Test/Build Signals
- Build coverage comes from all enabled DesignWare MMC host variants including the core driver and platform glue modules.
- `CONFIG_FAULT_INJECTION` adds fault-injection fields to `struct dw_mci`, indicating expected test coverage for CRC/data error paths.
- Useful runtime signals include command/data timeout interrupts, IDMAC error interrupts, voltage-switch events, tuning callbacks, and reset/clock transitions.
