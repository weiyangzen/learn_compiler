# Research: sources/linux/drivers/mmc/host/atmel-mci.c

## Purpose

`atmel-mci.c` is the Atmel/AT91 MultiMedia Card Interface host driver. It supports up to two slots per controller, device-tree slot configuration, GPIO card-detect/write-protect, SDIO IRQs, debugfs register/request inspection, runtime PM, and three transfer engines selected by controller capability: generic PIO, legacy PDC, or dmaengine. The driver centralizes request serialization through a workqueue-driven finite state machine because multiple slots share one hardware controller.

## Important APIs and Data Structures

- `struct atmel_mci` is the shared controller state: MMIO base, scatterlist/PIO/PDC state, current slot/request/command/data, DMA channel/configuration, command/data status snapshots, FSM work, pending/completed event bitmaps, slot queue, timers, cached mode/config registers, clock, platform data, and capability flags.
- `struct atmel_mci_slot` represents one MMC slot with its `mmc_host`, slot select register value, SDIO IRQ mask, pending request, clock, GPIOs, and debounce timer.
- `struct atmel_mci_caps` records IP-version capabilities such as PDC availability, DMA config register, high-speed support, read/write proofing, odd clock divider, errata workarounds, and read-notbusy requirements.
- `atmci_ops` provides MMC host ops: request, set_ios, get_ro, get_cd, and enable_sdio_irq.
- `host->prepare_data`, `host->submit_data`, and `host->stop_transfer` are function pointers set at probe time to PIO, PDC, or DMA implementations.
- Debugfs show functions expose request state, registers, pending events, completed events, and FSM state.

## Control Flow

Probe reads resources and IRQ, allocates `struct atmel_mci`, parses child slot nodes, enables the `mci_clk`, resets the controller, requests the IRQ, derives IP capabilities from the version register, attempts dmaengine setup, chooses DMA/PDC/PIO operations, enables runtime PM, initializes each configured slot, and allocates a coherent bounce buffer when the hardware lacks read/write proofing.

`atmci_request()` validates card presence and unsupported block shapes, then calls `atmci_queue_request()`. If the controller is idle, `atmci_start_request()` becomes active immediately; otherwise the slot is added to the shared queue. Request start optionally resets the controller, switches the active slot, sends the 74-clock init sequence when needed, programs timeouts and block sizes, prepares data, submits data transfer, sends the command, prepares the stop command, and enables relevant interrupts.

Interrupts are intentionally minimal: `atmci_interrupt()` snapshots status, disables interrupt sources, records `cmd_status` or `data_status`, handles PDC buffer rollover and PIO FIFO service, sets event bits, and queues `bh_work`. `atmci_work_func()` consumes events through states `STATE_SENDING_CMD`, `STATE_DATA_XFER`, `STATE_WAITING_NOTBUSY`, `STATE_SENDING_STOP`, and `STATE_END_REQUEST`, then calls `atmci_request_end()` to complete the request and start the next queued slot.

## Dependencies

- MMC core and SDIO definitions for host ops, capabilities, command/data flags, and request completion.
- Device tree and firmware GPIO APIs for per-slot `reg`, `bus-width`, `cd`, `wp`, and `non-removable` properties.
- Clock, runtime PM, pinctrl PM, regulator, timer, workqueue, debugfs, and seq_file APIs.
- dmaengine and DMA mapping APIs for the modern transfer path.
- Atmel PDC register definitions from `linux/atmel_pdc.h`.

## Integration Points

- The platform driver matches `atmel,hsmci` and is named `atmel_mci`.
- Child OF nodes represent slots; each configured slot gets its own `mmc_host` but shares controller state and IRQ.
- `mmc_regulator_get_supply()` and `mmc_regulator_set_ocr()` manage slot VMMC supplies.
- GPIO card-detect interrupts debounce through `detect_timer` and call `mmc_detect_change()`.
- Runtime PM maps system sleep onto `pm_runtime_force_suspend/resume` and gates the MCI clock in runtime suspend/resume.

## Risks

- Shared-controller, multi-slot locking is complex: `host->lock`, queue state, active slot, request fields, and event bitmaps must remain ordered with IRQ writes and memory barriers.
- PDC and early IP variants have documented errata around data ordering, block-size multiples, read/write proofing, and reset-after-transfer behavior.
- `atmci_request()` completes invalid multi-block odd-length requests but does not return immediately after `mmc_request_done()`, so any behavioral change around that path should be checked carefully.
- DMA callback constraints are explicit: request completion cannot run directly from the dmaengine callback.
- Card removal can occur while a request is queued or active; the cleanup path must cancel commands/data, reset the controller, and complete exactly once.

## Test and Build Signals

- Build requires Atmel PDC definitions, dmaengine, GPIO consumer, OF, debugfs optional support, and runtime PM symbols.
- Runtime logs include controller version, chosen transfer engine (`using DMA`, `using PDC`, or `using PIO`), slot init details, and FSM debug traces.
- High-value tests include one-slot and two-slot arbitration, GPIO card insertion/removal during active data, SDIO IRQ delivery, DMA fallback to PIO for unaligned transfers, PDC bounce-buffer behavior, timeout timer recovery, runtime suspend/resume, and debugfs register reads.
- Compile/static checks should inspect event ordering around `smp_wmb()`, DMA/PDC map-unmap pairing, and request completion from workqueue versus IRQ context.
