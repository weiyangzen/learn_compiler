# Research: sources/linux/drivers/scsi/lpfc/lpfc_sli4.h

## Purpose
`lpfc_sli4.h` defines the SLI-4-specific hardware interface model for the `lpfc` Fibre Channel driver. It describes queue types, queue geometry, FCoE fabric records, PCI/register mappings, resource extents, XRI/RPI/VPI/VFI tracking, hardware queue sets, interrupt/vector affinity metadata, and prototypes for SLI-4 setup, queue, mailbox, FCF, abort, and resource functions.

## Important APIs/Data Structures
`enum lpfc_sli4_queue_type` and `enum lpfc_sli4_queue_subtype` classify EQ, CQ, WQ, RQ, MQ, ELS, mailbox, I/O, NVMe, NVMET, and unsolicited queues. `struct lpfc_queue` is the generic queue descriptor: it records queue IDs, host/HBA indexes, page layout, doorbell register, queue type/subtype, work items, polling mode, associated queue, hardware queue number, counters, and the page array accessed by `lpfc_sli4_qe()`.

`struct lpfc_sli4_hdw_queue` groups the fast-path EQ/CQ/WQ tuple and its per-queue I/O buffer lists, aborted I/O lists, multi-XRI pool, FC-4 counters, and per-hardware-queue SGL/command-response buffer pools. `struct lpfc_sli4_hba` is the SLI-4 extension embedded in the HBA: it stores mapped config/control/doorbell registers, interface-type-specific registers, queue pointers, queue sizes, resource bitmaps and ID arrays, FCF state, work queues, link state, CPU vector mapping, bootstrap mailbox, and SLI-4 operation callbacks.

FCF and FCoE state is modeled by `struct lpfc_fcf`, `struct lpfc_fcf_rec`, priority records, and connection table records. Resource objects include `struct lpfc_sglq`, `struct lpfc_rpi_hdr`, `struct lpfc_rsrc_blks`, `struct lpfc_multixri_pool`, and context structures for RDP and LCB operations.

The function prototypes are the external API for SLI-4: HBA reset/setup, queue allocation/create/destroy, mailbox SGE setup, SGL/RPI posting, FCF scan/read/unregister, VPI init, CQ/EQ doorbells, aborted XRI processing, and per-hardware-queue SGL buffer allocation.

## Control Flow
SLI-4 initialization flows through PCI status/reset helpers into HBA setup, queue allocation, EQ/CQ/WQ/RQ/MQ creation, SGL/RPI posting, and FCF discovery. I/O submission uses hardware queues and SGL/XRI resources; completions arrive through EQ/CQ entries and are dispatched to mailbox, ELS, FCP, NVMe, NVMET, or unsolicited paths. Doorbell helpers update consumed CQ/EQ counts and optionally rearm queues. FCF rediscovery, async events, and XRI abort notifications are queued into service-path work lists for deferred processing.

## Dependencies
The header depends on Linux IRQ polling and CPU frequency headers, lpfc hardware bitfield/register definitions, kernel list/spinlock/workqueue/timer/cpumask facilities, and driver-private types including `lpfc_hba`, `lpfc_vport`, `lpfc_nodelist`, mailbox queues, FCF records, and NVMe/NVMET buffers.

## Integration Points
This is the main contract between lpfc initialization, SLI queue management, interrupt handling, FCoE discovery, SCSI/NVMe fast paths, VMID/vport setup, and debug/stat collection. `lpfc_vport.c` calls `lpfc_sli4_init_vpi()` for NPIV vports. Completion code uses the queue descriptors and `lpfc_sli4_unrecoverable_port()` to interpret interface type 2 port status.

## Risks
Queue geometry and register programming must match firmware-advertised capabilities; bad entry counts, page sizes, or doorbell formats can corrupt queue state. Resource accounting for XRI/RPI/VPI/VFI is shared across fast paths and teardown paths, so bitmap/list mismatches can create reuse or leak bugs. Multi-queue CPU affinity and polling/interrupt mode can race with queue teardown if work items are not drained. FCF rediscovery state has multiple flags that must remain consistent during failover.

## Test/Build Signals
Build signals include successful compilation of SLI-4 lpfc configurations with optional debugfs and NVMe/NVMET paths. Runtime validation should show queue setup/teardown without leaks, working interrupt and polling completions, successful FCF discovery, stable vport VPI initialization, clean XRI abort processing, and no unrecoverable port false positives during normal reset/recovery tests.
