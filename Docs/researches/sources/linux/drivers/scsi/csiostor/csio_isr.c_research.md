# Research: sources/linux/drivers/scsi/csiostor/csio_isr.c

## Purpose
`csio_isr.c` implements interrupt mode selection, IRQ allocation/freeing, and top-half handlers for non-data, firmware-event, mailbox, and SCSI completion interrupts. It supports MSI-X with separate non-data/FW-event/SCSI vectors, MSI, and shared INTx fallback.

## Important APIs/Data Structures
Public entry points are `csio_request_irqs()`, `csio_intr_enable()`, `csio_intr_disable()`, `csio_scsi_intx_handler()`, and `csio_fwevt_intx_handler()`. Internal handlers include `csio_nondata_isr()`, `csio_fwevt_isr()`, `csio_fcoe_isr()`, `csio_scsi_isr()`, and `csio_scsi_isr_handler()`.

The file uses `struct csio_hw`, `struct csio_q`, `struct csio_scsi_qset`, `struct csio_msix_entries`, `struct irq_affinity`, and SCSI completion queues of `struct csio_ioreq`.

## Control Flow
`csio_intr_enable()` tries MSI-X when requested, otherwise MSI, otherwise INTx. MSI-X allocation computes the requested vector count from per-port SCSI queue sets plus two extra vectors, applies firmware queue limits, distributes vectors across physical ports, and records interrupt indices for mailbox, firmware-event, and SCSI queues. `csio_request_irqs()` installs the matching Linux IRQ handlers.

The non-data MSI-X handler checks PCI channel state, handles slow hardware interrupts, processes mailbox interrupts, and schedules the event worker when firmware events are pending. The firmware-event handlers drain the FW event queue through `csio_fwevtq_handler()` and schedule `evtq_work`. SCSI handlers process ingress queue completions with `csio_wr_process_iq()`, classify normal versus abort/close completions, invoke the per-I/O callback, release DDP buffers, and return ioreqs to the SCSI freelist. INTx/MSI mode uses `csio_fcoe_isr()` to handle slow interrupts, the forward interrupt queue, mailbox interrupts, and event-worker scheduling in one handler.

## Dependencies
This file depends on Linux interrupt, PCI IRQ vector, CPU mask, and IRQ affinity APIs. It uses local work-request queue processing, SCSI completion helpers, mailbox ISR handling, hardware slow interrupt handling, event worker scheduling, and SCSI request-pool helpers declared in the listed headers.

## Integration Points
`csio_init.c` calls `csio_intr_enable()` during queue configuration and `csio_request_irqs()` after firmware queues are created. Queue allocation passes `csio_scsi_intx_handler()` and `csio_fwevt_intx_handler()` as work-request callbacks for INTx processing. `csio_mb.c` supplies mailbox ISR handling, and `csio_hw` event code consumes the `CSIO_HWF_FWEVT_PENDING` flag set here.

## Risks
IRQ free loops must match the actual vectors requested; reduced queue-set counts and partial failures make this sensitive. SCSI abort completion handling guards against double `scsi_done()` when abort timeout races firmware completion; regressions here can double-complete commands or leak ioreqs. INTx disables the PF interrupt at entry and depends on lower queue processing to rearm correctly. All handlers must return `IRQ_NONE` for offline PCI channels to cooperate with PCI error recovery.

## Test/Build Signals
Build should cover MSI-X affinity APIs and all handler prototypes. Runtime signals include correct mode log selection, expected `/proc/interrupts` vector names for MSI-X, SCSI I/O completion under MSI-X/MSI/INTx, mailbox completions scheduling the event worker, no stray interrupt storms, correct behavior when vector allocation is constrained, and clean `csio_intr_disable(..., true)` without freeing unrequested IRQs.
