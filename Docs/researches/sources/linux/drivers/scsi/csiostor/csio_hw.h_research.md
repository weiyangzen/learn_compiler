# Research: sources/linux/drivers/scsi/csiostor/csio_hw.h

## Purpose
`csio_hw.h` is the central hardware contract for the Chelsio FCoE storage driver. It defines adapter-wide limits, queue sizing, interrupt modes, firmware event types, per-port link state, FCoE resource accounting, PCI/register access helpers, logging helpers, and the master `struct csio_hw` that ties together SCSI, work-request, mailbox, management, interrupt, debugfs, and local-node state.

## Important APIs/Data Structures
Key constants include `CSIO_MAX_PPORTS`, `CSIO_MAX_SCSI_QSETS`, `CSIO_MAX_MSIX_VECS`, queue sizes for firmware-event and management queues, firmware/flash constants, and hardcoded SGE defaults used when firmware configuration is absent.

Important structures are `struct csio_hw`, `struct csio_pport`, `struct link_config`, `struct csio_fcoe_res_info`, `struct csio_hw_stats`, `struct csio_mgmtm`, `struct csio_evt_msg`, `struct csio_scsi_qset`, and `struct csio_scsi_cpu_info`. The header also defines `enum csio_hw_ev`, `enum csio_evt`, `enum csio_intr_mode`, firmware capability conversion prototypes, register read/write macros, and subsystem accessors such as `csio_hw_to_mbm()`, `csio_hw_to_wrm()`, and `csio_hw_to_scsim()`.

## Control Flow
The header has no direct runtime flow, but it defines the state-machine and subsystem entry points used by the rest of the driver. Probe paths allocate and initialize `struct csio_hw`, call `csio_hw_init()`, start the hardware with `csio_hw_start()`, configure queues with `csio_config_queues()`, request interrupts with `csio_request_irqs()`, and later stop/reset/exit through the matching prototypes. Firmware and mailbox events move through `csio_enqueue_evt()`, `csio_evtq_worker()`, `csio_fwevtq_handler()`, and mailbox completion helpers declared here.

## Dependencies
This header depends on Linux PCI, device, workqueue, list, mempool, I/O accessor, and SCSI FC transport headers. It also depends on local Chelsio headers for chip operations, work-request queues, mailbox commands, SCSI state, core definitions, T4/T5 register definitions, and firmware messages.

## Integration Points
Every listed implementation file includes or is shaped by this contract. `csio_init.c` owns allocation, PCI binding, queue setup, debugfs memory files, and SCSI host registration for `struct csio_hw`. `csio_isr.c` uses interrupt indices and flags. `csio_mb.c` uses mailbox and firmware state fields. `csio_lnode.c` and `csio_rnode.c` use the hardware lock, event queues, FCoE resource info, root lnode pointer, and mempools.

## Risks
`struct csio_hw` is the cross-module ownership hub, so field semantics are tightly coupled to locking and teardown order. Interrupt indices, queue sizing, and flags such as `CSIO_HWF_Q_MEM_ALLOCED`, `CSIO_HWF_Q_FW_ALLOCED`, and `CSIO_HWF_HOST_INTR_ENABLED` must remain consistent with queue and IRQ lifetimes. The register access macros assume BAR0 is mapped in `hw->regstart`; use after unmap or before mapping is fatal. Event payload size is fixed at 512 bytes, so firmware event copies must not exceed that contract.

## Test/Build Signals
Build coverage should compile the whole `csiostor` driver with the Chelsio firmware/register headers and SCSI FC transport enabled. Runtime signals include successful PCI probe, BAR mapping, queue creation, interrupt mode selection, firmware event processing, valid debugfs memory reads, and clean `csio_hw_stop()`/`csio_hw_exit()` teardown without stale event, mailbox, lnode, or queue state.
