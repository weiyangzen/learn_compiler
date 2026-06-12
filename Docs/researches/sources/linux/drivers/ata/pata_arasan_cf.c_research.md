# Research: sources/linux/drivers/ata/pata_arasan_cf.c

## Purpose
`pata_arasan_cf.c` drives an Arasan CompactFlash controller in True IDE mode on platform systems. Unlike simpler libata PATA drivers, it owns controller clocks, shared/global interrupt routing, controller-local transfer registers, hotplug state, and a staged DMA path that uses an external DMA engine plus workqueues to move data through the controller FIFO.

## Important APIs and data structures
- `struct arasan_cf_dev` is the central state container: host pointer, clock, MMIO base, IRQ, DMA status, card-presence bit, completions, work items, DMA channel, and the currently active queued command.
- `cf_init()`, `cf_exit()`, `cf_card_reset()`, and `cf_ctrl_reset()` manage controller bring-up and shutdown.
- `arasan_cf_interrupt()` handles controller/global interrupt acknowledgment, card detect, FIFO-available events, transfer-done events, and PIO transfer errors.
- `sg_xfer()`, `dma_xfer()`, `data_xfer()`, and `delayed_finish()` implement the DMA data path with FIFO-sized chunks and delayed completion polling.
- `arasan_cf_qc_issue()` intercepts DMA commands, selects the device, loads the taskfile, stores `acdev->qc`, and launches asynchronous DMA work.
- `arasan_cf_freeze()` and `arasan_cf_error_handler()` integrate controller reset and work cancellation with libata error handling.

## Control flow
1. `arasan_cf_probe()` maps registers, acquires the clock, allocates one-port libata host state, applies platform quirks that may disable PIO/MWDMA/UDMA, initializes completions/work items, sets ATA register windows, and calls `cf_init()`.
2. `cf_init()` enables the clock, sets the interface clock rate, switches the hardware into True IDE mode, and enables both CF-local and shared global IRQs.
3. Normal PIO commands fall through to `ata_sff_qc_issue()`. DMA commands enter `arasan_cf_qc_issue()`, which loads the taskfile and schedules `data_xfer()` via `arasan_cf_dma_start()`.
4. `data_xfer()` acquires a DMA channel, iterates scatter-gather segments, uses `sg_xfer()` to coordinate FIFO availability interrupts with DMA memcpy operations, and either schedules `delayed_finish()` or completes/error-resets the command.
5. Interrupts signal card insertion/removal, FIFO availability, transfer completion, or transfer error; hotplug events freeze the port so libata EH can rescan.

## Dependencies
The driver depends on libata SFF error handling, generic clock APIs, DMAengine memcpy support, platform resources, delayed work/completions, and optional OF matching. It also uses controller-specific register definitions from `linux/pata_arasan_cf_data.h`.

## Integration points
Integration is deeper than a normal PCI PATA driver: platform probe/remove, runtime PM suspend/resume, hotplug notification through `ata_ehi_hotplugged()`, and external DMAengine channel allocation during command execution. The ops table inherits from `ata_sff_port_ops` rather than BMDMA because the DMA transport is controller-specific.

## Risks
The asynchronous design is the main risk. Correctness depends on tight coordination between the controller IRQs, completion objects, delayed work, and DMAengine callbacks. Timeout paths explicitly reset the controller and mark host-bus errors, which is safer than hanging but may be disruptive. Another risk is that platform quirks can zero out mode masks or remove `set_piomode()`, so capability exposure is highly board-dependent.

## Test/build signals
Build signals include OF matching, PM ops, extensive debug register dumps, and explicit error logging for DMA channel acquisition and transfer timeouts. There are no standalone tests; practical validation should cover hotplug, PIO-only operation, DMA reads/writes, timeout recovery, and suspend/resume with an inserted card.
