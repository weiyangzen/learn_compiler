# Research: sources/linux/drivers/scsi/bnx2fc/bnx2fc.h

## Purpose
`bnx2fc.h` is the shared private header for the QLogic/Broadcom FCoE offload driver. It pulls in Linux, SCSI, libfc, libfcoe, CNIC, and firmware HSI headers; defines driver-wide constants; and declares the central HBA, interface, target/session, command, request, and worker structures used across the module.

## Important APIs/Data Structures
Important constants define queue sizes, payload limits, XID ranges, timeouts, task sizes, and debug/version strings, including `BNX2FC_NAME`, `BNX2FC_VERSION`, `BNX2FC_SQ_WQES_MAX`, `BNX2FC_NUM_MAX_SESS`, `BNX2FC_MAX_PAYLOAD`, `BNX2FC_TASK_SIZE`, and `BNX2FC_IO_TIMEOUT`.

Core structures:

- `struct bnx2fc_hba`: adapter/CNIC/PCI/netdev state, firmware resources, task contexts, hash tables, statistics, offloaded-session list, wait queues, and vport list.
- `struct bnx2fc_interface`: per-netdevice FCoE controller binding with packet handlers, workqueue, VLAN state, enable state, and timeout policy.
- `struct bnx2fc_rport`: offloaded remote-port/session state, queue DMA areas, doorbells, connection IDs, locks, command queues, timers, and session flags.
- `struct bnx2fc_cmd`: per-I/O, task-management, ABTS, ELS, cleanup, or sequence-cleanup request state, including refcounting, task context, SGL/BDT, callbacks, completions, status fields, and recovery flags.
- `struct bnx2fc_mp_req`, `struct bnx2fc_els_cb_arg`, `struct io_bdt`, `struct bnx2fc_work`, and `struct bnx2fc_unsol_els`: helper state for mid-path ELS, buffer descriptors, deferred CQ work, and unsolicited frames.

The header also declares all cross-file entry points used by the selected implementation files and by adjacent `bnx2fc_io.c`/`bnx2fc_tgt.c`.

## Control Flow
This header does not implement runtime logic, but it defines the state transitions and cross-file call graph. Driver lifecycle starts from `bnx2fc_fcoe.c`, initializes HBA firmware resources via `bnx2fc_hwi.c`, discovers/offloads sessions, and then posts commands through queue/task helpers. Completions flow back through KCQ/CQ processing, dispatch to command-type handlers, and release or recover `bnx2fc_cmd` objects. ELS helpers allocate mid-path commands and callbacks using these shared structures.

## Dependencies
Dependencies include core kernel facilities, PCI/DMA/workqueues/timers/kthreads, SCSI midlayer, FC transport, libfc/libfcoe, FIP/FC/FCP protocol headers, the local HSI and constants headers, and Broadcom CNIC/bnx2x firmware request headers.

## Integration Points
This file is included by all listed `bnx2fc` implementation files. It bridges:

- SCSI host callbacks to FCoE command posting and error handling.
- libfc/libfcoe controller and lport operations to driver transmit, ELS, and rport event handlers.
- CNIC ULP callbacks to firmware initialization, KCQ handling, and network events.
- Firmware HSI structures to driver-owned DMA resources and queue bookkeeping.

## Risks
Because this is the central private ABI, structure layout and flag semantics affect all module objects. Flag values are mixed between bit indices and bit masks depending on field, so call sites must use `test_bit()` only with bit-index flags and ordinary bitwise logic only with masks. Locking is distributed across HBA, target, CQ, and per-CPU queues; misuse can race command completion, timer cleanup, or session teardown. Constants such as queue depth, XID range, and payload size must remain compatible with firmware limits.

## Test/Build Signals
Build signal is successful compilation of every `bnx2fc-y` object against these declarations. Runtime signals include module load, CNIC registration, firmware init, session offload, SCSI I/O, ELS recovery, and unload without leaked commands or pending work. Static analysis should pay attention to refcount, timer, and spinlock paths involving `struct bnx2fc_cmd` and `struct bnx2fc_rport`.
