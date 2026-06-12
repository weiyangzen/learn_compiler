# Research: sources/linux/drivers/ata/libata-sff.c

## Purpose
`libata-sff.c` implements the classic taskfile/SFF execution engine used by legacy IDE-style ATA controllers and by BMDMA-capable variants. It provides port operations for register I/O, PIO state-machine execution, interrupt handling, reset/error recovery, PCI host setup, and the BMDMA data path built on top of the same SFF primitives.

## Important APIs/Data Structures
- `ata_sff_port_ops`, `ata_bmdma_port_ops`, and `ata_bmdma32_port_ops`: reusable `struct ata_port_operations` tables exported to low-level host drivers.
- Register-level helpers: `ata_sff_check_status()`, `ata_sff_tf_load()`, `ata_sff_tf_read()`, `ata_sff_exec_command()`, `ata_sff_dev_select()`, `ata_sff_irq_on()`, `ata_sff_freeze()`, `ata_sff_thaw()`.
- PIO/HSM engine: `ata_sff_qc_issue()`, `ata_sff_hsm_move()`, `ata_sff_port_intr()`, `ata_sff_interrupt()`, `ata_sff_queue_pio_task()`, `ata_sff_flush_pio_task()`, `ata_sff_pio_task()`, `ata_pio_sector()`, `ata_pio_sectors()`, `atapi_send_cdb()`, `atapi_pio_bytes()`.
- Reset and classification helpers: `ata_sff_prereset()`, `ata_sff_softreset()`, `sata_sff_hardreset()`, `ata_sff_postreset()`, `ata_sff_dev_classify()`, `ata_sff_wait_after_reset()`.
- PCI/BMDMA helpers: `ata_pci_sff_prepare_host()`, `ata_pci_sff_activate_host()`, `ata_pci_sff_init_one()`, `ata_bmdma_qc_prep()`, `ata_bmdma_qc_issue()`, `ata_bmdma_port_intr()`, `ata_pci_bmdma_init_one()`.
- Core state is carried in `struct ata_port`, especially `ap->ioaddr`, `ap->hsm_task_state`, `ap->ctl`, `ap->last_ctl`, `ap->sff_pio_task`, and BMDMA fields like `ap->bmdma_prd`.

## Control Flow
- Command execution begins in `ata_sff_qc_issue()` for non-DMA protocols. It optionally marks polling mode, selects the target device, writes the taskfile, sets the HSM state, and either relies on interrupts or queues `ata_sff_pio_task()` on the dedicated workqueue.
- `ata_sff_hsm_move()` is the core host state machine. It advances through `HSM_ST_FIRST`, `HSM_ST`, `HSM_ST_LAST`, and `HSM_ST_ERR`, validating status bits, transferring PIO data, sending ATAPI CDBs, and escalating protocol violations into libata error masks.
- Interrupt-driven completions route through `ata_sff_port_intr()` and host-wide `ata_sff_interrupt()`. The latter scans ports, skips polling QCs, retries if IRQ status looks stale, and handles shared IRQ behavior.
- Polling-driven completions reuse the same HSM logic from `ata_sff_pio_task()`, which busy-waits briefly, sleeps, and then requeues itself if the device is still busy.
- Reset flow starts with `ata_sff_prereset()`, then chooses SRST or SATA hardreset. `ata_sff_softreset()` probes for master/slave presence, asserts `ATA_SRST`, waits for readiness, and classifies signatures; `ata_sff_postreset()` finishes common postreset work and restores device control.
- Error handling drains stale FIFO data before invoking the standard EH path. BMDMA-specific EH additionally stops the DMA engine and converts timeout-plus-`ATA_DMA_ERR` into host-bus error reporting.
- BMDMA extends the SFF path: `ata_bmdma_qc_prep()` fills the PRD table, `ata_bmdma_setup()` programs DMA registers and then issues the ATA command, `ata_bmdma_start()` asserts DMA start, and `ata_bmdma_port_intr()` stops DMA before feeding the remaining completion back into the common SFF interrupt/HSM logic.

## Dependencies
- Depends on libata core types and helpers from `linux/libata.h` and local `libata.h`, including QC lookup/completion, reset helpers, EH helpers, and taskfile tracing.
- Uses kernel workqueues, PCI managed resource helpers, coherent DMA allocation, scatter-gather mapping, MMIO/PIO accessors, and optional tracing via `trace/events/libata.h`.
- BMDMA support is compiled under `CONFIG_ATA_BMDMA`; PCI host setup is compiled under `CONFIG_PCI`.

## Integration Points
- This file is the default execution backend for many legacy or compatibility-mode ATA low-level drivers that inherit `ata_sff_port_ops` or `ata_bmdma_port_ops` instead of reimplementing taskfile handling.
- It sits directly under higher-level SCSI/SAT translation in `libata-scsi.c`; translated QCs eventually terminate here for actual register programming and completion sequencing.
- PCI helpers bind host instances to the generic libata host lifecycle: allocate host, map BARs, request IRQs, and register with the SCSI layer.
- Tracepoints emitted around taskfile loads, HSM state transitions, PIO transfers, and BMDMA state changes connect it to `libata-trace.c` formatting helpers and trace event consumers.

## Risks
- The HSM logic encodes many hardware-specific protocol tolerances. Small changes to status-bit interpretation can turn benign quirks into freezes or false EH escalation.
- Polling/interrupt duality shares state through `ap->hsm_task_state` and `ap->sff_pio_task_link`; races here can lead to double completion or invalid state transitions if locking assumptions are violated.
- PIO code assumes per-sector buffers do not cross page boundaries unexpectedly; higher layers try to enforce this, but mismatches can corrupt data.
- BMDMA PRD generation must respect 64K boundary rules and controller quirks. Incorrect splitting or start/stop ordering would cause DMA corruption or stuck engines.
- PCI init helpers silently dummy out unusable ports; low-level drivers relying on two active ports need to handle that degraded topology correctly.

## Test/Build Signals
- Build signals come from exported symbols and config gating: `CONFIG_ATA_SFF`, `CONFIG_ATA_BMDMA`, and `CONFIG_PCI` must all compile cleanly across the many entry points used by other drivers.
- Runtime signals include successful PIO reads/writes, ATAPI packet handling, correct reset classification, shared IRQ handling without storms, and recovery from lost interrupts.
- DMA validation should cover PRD splitting, host-bus error reporting, simplex/PIO fallback behavior, and stop/start sequencing across both ATA and ATAPI DMA commands.
- Error-path tests are especially valuable: status/HSM violations, FIFO drain before reset, timeout conversion to host-bus errors, and polling-mode completion on controllers without interrupt-driven PIO support.
