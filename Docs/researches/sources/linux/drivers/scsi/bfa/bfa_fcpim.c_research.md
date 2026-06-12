# Research: sources/linux/drivers/scsi/bfa/bfa_fcpim.c

## Purpose
Implements the BFA low-level FCP initiator mode module for QLogic/Brocade BR-series Fibre Channel adapters. It owns firmware-visible initiator nexus objects, SCSI I/O resources, task management commands, I/O profiling, LUN masking helpers, resource reconfiguration, and persistent I/O throttle configuration.

## Important APIs/Data Structures
Primary public entry points include `bfa_fcp_meminfo`, `bfa_fcp_attach`, `bfa_fcp_iocdisable`, `bfa_fcp_res_recfg`, `bfa_itnim_create`, `bfa_itnim_online`, `bfa_itnim_offline`, `bfa_ioim_alloc`, `bfa_ioim_start`, `bfa_ioim_abort`, `bfa_tskim_alloc`, `bfa_tskim_start`, LUN-mask operations, and throttle operations. The central objects are `struct bfa_fcp_mod_s`, `struct bfa_fcpim_s`, `struct bfa_itnim_s`, `struct bfa_ioim_s`, `struct bfa_ioim_sp_s`, `struct bfa_tskim_s`, and `struct bfa_iotag_s`. Firmware messages are built with BFI ITN, IOIM, and TSKIM request/response structures.

## Control Flow
Attach-time flow starts with `bfa_fcp_meminfo`, which clamps configured resource counts, computes KVA/DMA needs, and registers sense-buffer DMA segments. `bfa_fcp_attach` records final resource limits, publishes sense-buffer bases to IOCFC, initializes FCPIM arrays, builds IO tag queues, and allocates the per-rport ITN dispatch table.

ITN control uses a state machine from `uninit` through created, firmware create, online, cleanup/offline/delete, SLER, IOC disable, and firmware delete states. Online sends `BFI_ITN_H2I_CREATE_REQ`; offline/delete performs I/O and TM cleanup before sending `BFI_ITN_H2I_DELETE_REQ`. Request-queue-full paths register wait elements and resume through `BFA_ITNIM_SM_QRESUME`.

I/O flow allocates an IO tag from `iotag_ioim_free_q`, links the `bfa_ioim_s` to the ITN active queue, optionally allocates SG pages, builds FCP command and SGE payloads, and posts read/write/generic IOIM messages. Completion ISR paths translate firmware status into state-machine events, queue host callbacks, free SG pages, and return IO tags when firmware allows reuse. Abort and cleanup paths send explicit abort or cleanup requests and account for host abort, resource-free, unknown-tag, sequence-recovery retry, and path-timeout cases.

Task management flow allocates a `bfa_tskim_s`, gathers affected IOs by target or LUN scope, sends a firmware TM request if the ITN is online, waits for TM completion, then cleans up matching IOs before calling the upper-layer completion. IOC failure and ITN offline paths convert active TMs and IOs into failure callbacks while preserving wait-counter completion ordering.

## Dependencies
Depends on `bfad_drv.h` and `bfa_modules.h`, plus structures and macros declared in `bfa_fcpim.h` and related included headers. Runtime dependencies include BFA state-machine helpers, request queues, callback queues, wait counters, timers, SG page allocator, BFI message formats, Linux SCSI command/scatterlist APIs, DMA direction values, jiffies/HZ, persistent dconf accessors, BFA FCS lookup helpers for LUN masking, and driver callbacks such as `bfa_cb_ioim_done`, `bfa_cb_tskim_done`, and `bfa_cb_itnim_online/offline`.

## Integration Points
The FCS initiator module calls `bfa_itnim_create`, `bfa_itnim_online`, and `bfa_itnim_offline` after PRLI and rport state transitions. The Linux SCSI front end allocates and starts IOIM/TSKIM objects and receives completions through `bfa_cb_ioim_*` and `bfa_cb_tskim_done`. Firmware completion dispatch reaches this file through ITN, IOIM, IOIM good-completion, and TSKIM ISR functions. Persistent management code calls the LUN mask and throttle helpers, and IOC/port lifecycle code calls attach, resource reconfiguration, and IOC-disable hooks.

## Risks
The code relies on exact queue membership and state-machine sequencing; misplaced list operations can leak IO tags, double-complete SCSI commands, or leave ITN cleanup waits stuck. Request-queue-full and SG-page wait paths must cancel wait elements on abort, delete, or IOC failure. The IO tag retry bits share storage with tag identity, so retry updates and mask operations must remain consistent with firmware response tags. LUN mask add/delete scans update persistent dconf state and can leave stale `lp_tag`/`rp_tag` data if rport lookup or unit-attention handling changes. `bfa_itnim_get_ioprofile` notes a 32-bit time overflow concern for stored profile start time.

## Test/Build Signals
Build coverage comes from the bfa SCSI driver objects using this file and the BFI/FCS headers. Useful tests exercise attach-time resource clamping, IO allocation exhaustion, SG-page wait/resume, request-queue-full resume, normal and good completion paths, abort races with completion, path TOV cleanup, SLER-triggered implicit logout, TM target/LUN scoping, IOC disable while IO/TM callbacks are pending, LUN mask persistence, and throttle read/write behavior in min-config and normal dconf modes.
