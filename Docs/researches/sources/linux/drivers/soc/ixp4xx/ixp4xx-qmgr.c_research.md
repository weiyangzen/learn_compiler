# Research: sources/linux/drivers/soc/ixp4xx/ixp4xx-qmgr.c

## Purpose
This file implements the Intel IXP4xx hardware Queue Manager support driver. It manages queue SRAM allocation, queue status checks, queue entries, interrupt source selection, IRQ enable/disable, and exported queue request/release APIs for other IXP4xx drivers.

## Important APIs and Data Structures
Exports include `qmgr_put_entry`, `qmgr_get_entry`, queue status helpers, `qmgr_set_irq`, `qmgr_enable_irq`, `qmgr_disable_irq`, queue request API (`__qmgr_request_queue` or debug wrapper), and `qmgr_release_queue`. Global state includes mapped `qmgr_regs`, two IRQ numbers, a spinlock, SRAM allocation bitmap, and per-queue IRQ handler/context arrays.

## Control Flow
Probe maps queue manager registers, obtains two IRQs, resets status/source/enable/SRAM registers, chooses rev-A0-specific IRQ handlers or the common handler, requests both IRQs, reserves the initial SRAM pages, initializes the spinlock, and logs initialization. Queue request validates queue size and watermarks, finds free SRAM pages with a shifting bitmap, writes queue config, and takes a module reference. Release drains entries, clears SRAM config and bitmap bits, clears handler state, and drops the module reference. IRQ handlers acknowledge status and dispatch registered per-queue callbacks.

## Dependencies
The driver depends on platform resources, raw MMIO, IXP4xx CPU revision helpers, interrupt APIs, spinlocks, and public queue manager headers.

## Integration Points
IXP4xx Ethernet and HSS drivers use the exported queue APIs to allocate hardware queues and register queue interrupt callbacks. The two hardware IRQs cover low and high queue halves.

## Risks
Several invalid states use `BUG_ON`, so bad queue numbers or releasing unrequested queues can crash. Releasing a nonempty queue logs each drained entry. The rev-A0 interrupt handlers use alternate status logic that must match hardware revision detection. Static global state supports one queue manager instance.

## Test and Build Signals
Build with `CONFIG_IXP4XX_QMGR`. Runtime signals include initialization log, successful queue allocation for valid sizes 16/32/64/128 dwords, watermark validation, IRQ callback delivery, and clean release with no residual queue entries.
