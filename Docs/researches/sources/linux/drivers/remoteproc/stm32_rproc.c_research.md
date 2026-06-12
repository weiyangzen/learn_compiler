# Research: sources/linux/drivers/remoteproc/stm32_rproc.c

## Purpose
This file implements the STM32MP1 M4 remoteproc platform driver. It handles reset/hold-boot control through SCMI reset, syscon, or SMC, reserved memory translation, mailbox-based virtqueue and shutdown/detach signaling, watchdog crash reporting, coredump segment setup, IPC-only attach, and suspend wake behavior.

## Important APIs/Data Structures
Local data structures include `struct stm32_syscon`, `struct stm32_rproc_mem`, `struct stm32_rproc_mem_ranges`, `struct stm32_mbox`, and `struct stm32_rproc`. The `st_rproc_ops` table supplies prepare, start, stop, attach, detach, kick, ELF load/parse/find/sanity/get-boot, and loaded-resource-table callbacks.

## Control Flow
Probe coerces a 32-bit DMA mask, parses optional firmware name, allocates remoteproc, sets ELF coredump metadata, parses DT resources, parses `dma-ranges`, reads M4 state, marks already-running firmware as `RPROC_DETACHED`, creates a mailbox workqueue, requests mailbox channels, and registers with remoteproc core. Prepare enumerates reserved-memory regions, translates physical to device addresses, registers mapped carveouts, and adds coredump segments for non-vdev buffers. Start adds trace buffers to the coredump list, clears deep-sleep state, releases hold boot, then reasserts hold boot. Attach adds coredump traces and sets hold boot. Detach sends a detach mailbox if available and releases hold boot so firmware can auto-reboot. Stop sends shutdown if appropriate, holds boot, asserts reset, sets deep sleep, and updates M4 state. Mailbox callbacks queue work that locks the rproc and calls `rproc_vq_interrupt()` only while running/attached.

## Dependencies
The driver depends on reset, regmap/syscon, ARM SMCCC, mailbox, workqueues, OF reserved memory, wake IRQ helpers, DMA mapping, and remoteproc core/ELF/coredump functions.

## Integration Points
It matches `st,stm32mp1-m4`, integrates with remoteproc sysfs/debugfs through core registration, uses `remoteproc_virtio.c` for rpmsg/virtio, and uses syscon properties for M4 state and resource-table address in IPC-only mode. Watchdog IRQs report `RPROC_WATCHDOG` crashes to the core recovery workqueue.

## Risks
The loaded resource table is mapped with a fixed `RSC_TBL_SIZE` of 1024 bytes, so firmware contracts must reserve enough space and keep the table within that bound. Hold-boot has three control paths with different DT requirements, making configuration errors likely. Reserved-memory device-address translation depends entirely on parent `dma-ranges`. Mailbox shutdown/detach acks are best-effort warnings, so remote firmware may not stop cleanly. Workqueue and mailbox teardown must avoid queued work using freed channels.

## Test/Build Signals
Runtime signals include watchdog IRQ registration, optional wake IRQ behavior, M4 state detection, remoteproc detached mode when bootloader started firmware, mailbox acquisition warnings, and successful sysfs `start`/`stop`/`detach`. Build signals include OF match registration and simple PM ops compilation.
