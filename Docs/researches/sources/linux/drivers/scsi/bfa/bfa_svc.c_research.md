# Research: sources/linux/drivers/scsi/bfa/bfa_svc.c

## Purpose

`bfa_svc.c` implements the service-layer machinery for the QLogic/Brocade BFA Fibre Channel adapter driver. It sits below the FCS and BFAD driver layers and translates driver operations into BFI firmware messages, tracks resources, runs state machines, and dispatches asynchronous firmware completions back to upper layers.

Major services in this file include persistent logging, FC exchange packet handling, lport service login/logout, FC port state management, remote port lifecycle management, scatter-gather page allocation, unsolicited frame buffers, loopback and queue diagnostics, and D-port diagnostic operations.

## Important APIs and Data Structures

The file exports service entry points declared in `bfa_svc.h`, including `bfa_fcxp_*`, `bfa_lps_*`, `bfa_fcport_*`, `bfa_rport_*`, `bfa_sgpg_*`, `bfa_uf_*`, `bfa_fcdiag_*`, and `bfa_dport_*` APIs. These functions are the local interface between higher BFA/FCS code and firmware-facing request queues.

Important data structures are the module structures embedded under `struct bfa_s->modules`: `bfa_fcxp_mod_s`, `bfa_lps_mod_s`, `bfa_fcport_s`, `bfa_rport_mod_s`, `bfa_sgpg_mod_s`, `bfa_uf_mod_s`, and `bfa_fcdiag_s`. Each module owns a fixed resource pool, list heads for free/active/wait queues, and request-queue wait elements where firmware queue space may be temporarily unavailable.

Key resource objects are `struct bfa_fcxp_s` for FC exchange packets, `struct bfa_lps_s` for logical port services, `struct bfa_rport_s` for firmware-backed remote ports, `struct bfa_sgpg_s` for DMA scatter-gather pages, and `struct bfa_uf_s` for unsolicited received frames. The file also defines internal state-machine tables and functions for FC port, logical link notification, remote port, LPS, and D-port state transitions.

Persistent logging is handled with `bfa_plog_init`, `bfa_plog_str`, `bfa_plog_intarr`, `bfa_plog_fchdr`, and `bfa_plog_fchdr_and_pl`. These maintain a bounded ring of `bfa_plog_rec_s` records with validation and timestamps.

## Control Flow

Initialization is driven by per-module `*_meminfo` and `*_attach` routines. The memory-info routines size DMA and kernel virtual allocations from `struct bfa_iocfc_cfg_s`; the attach routines claim memory, initialize queues, set default state-machine states, and prepare firmware request wait elements.

FCXP flow begins with `bfa_fcxp_req_rsp_alloc`, which removes an exchange object from the request or response free pool and initializes internal or caller-supplied buffers. `bfa_fcxp_send` records request and response metadata, tries to reserve a `BFA_REQQ_FCXP` entry, waits if the queue is full, and otherwise calls `bfa_fcxp_queue`. Firmware completions enter `bfa_fcxp_isr`, pass through `hal_fcxp_send_comp`, and either call the completion directly for driver-owned exchanges or queue a host callback for non-FCS contexts.

LPS flow is a state machine around login, login-wait, online, N2N PID wait, logout, and logout-wait states. `bfa_lps_flogi` and `bfa_lps_fdisc` populate login attributes and send `BFA_LPS_SM_LOGIN`; firmware responses arrive through `bfa_lps_isr`, update login status and fabric data, move the object between login and active queues, and complete via FLOGI/FDISC callbacks. IOC disable pushes active and login-pending LPS objects offline.

FC port flow is controlled by `bfa_fcport_sm_*` states: uninitialized, enabling, link down, link up, disabling, disabled, stopped, IOC down/fail, D-port, dynamic D-port, and FAA misconfiguration. Public calls such as `bfa_fcport_enable`, `bfa_fcport_disable`, speed/topology configuration, statistics get/clear, beaconing, and BB credit recovery manipulate `struct bfa_fcport_s` and generate firmware messages. Firmware events enter `bfa_fcport_isr`, update link/QoS/FCoE/trunk state, and send link notifications through a separate link-notification state machine to avoid callback reentrancy.

RPORT flow allocates a software rport from a power-of-two resource pool, sends firmware create/delete messages as the FCS layer marks remote ports online or offline, and tracks pending delete/offline cases while creates are outstanding. `bfa_rport_isr` handles create/delete responses, QoS SCNs, LIP SCNs, and no-device events. Online/offline callbacks are called directly for FCS context or queued through the BFA callback queue otherwise.

SGPG flow is a small allocator. `bfa_sgpg_malloc` removes DMA SG pages from a free queue; `bfa_sgpg_mfree` returns them and satisfies waiters; `bfa_sgpg_wait` can partially allocate available pages before queueing a wait entry; `bfa_sgpg_wcancel` returns any partial allocation.

UF flow posts all available unsolicited frame buffers to firmware at start. When `bfa_uf_isr` receives a frame event, `uf_recv` dequeues the posted buffer, records data pointer/length, logs the FC header and first payload word, and invokes or queues the registered receive callback. `bfa_uf_free` returns a buffer to the free list and reposts buffers.

Diagnostic flow covers queue tests, loopback tests, and D-port state. Queue tests send patterns over firmware queues and validate inverted responses with a timer. Loopback validates operational state, disabled port state, speed support, and diagnostic locks before sending firmware loopback requests. D-port operations are state-machine driven and coordinate with FC port D-port/DD-port states, firmware request completions, and SCN result snapshots.

## Dependencies

This file depends on `bfad_drv.h`, `bfad_im.h`, `bfa_plog.h`, `bfa_cs.h`, and `bfa_modules.h`. It also relies heavily on BFI firmware message definitions, BFA queue helpers, BFA state-machine macros, timer helpers, callback queue helpers, DMA memory helpers, IOC/FCS/FCPIM interfaces, Linux list handling, byte-order conversion, kernel timers, and warning/logging macros.

Firmware communication is consistently routed through request queues such as `BFA_REQQ_FCXP`, `BFA_REQQ_LPS`, `BFA_REQQ_PORT`, `BFA_REQQ_RPORT`, and `BFA_REQQ_DIAG`, using `bfa_reqq_next`, `bfa_reqq_wait`, `bfa_reqq_produce`, and `bfi_h2i_set`.

## Integration Points

The service modules are attached by the broader BFA core through their `*_attach` routines and are reached by the PCI driver through the BFA core object in `struct bfad_s`. Upper layers call public functions for port configuration, lport login, rport lifecycle, FCXP send/receive, diagnostics, and unsolicited frame registration.

Firmware interrupt dispatchers call `bfa_fcxp_isr`, `bfa_lps_isr`, `bfa_fcport_isr`, `bfa_rport_isr`, `bfa_uf_isr`, and `bfa_fcdiag_intr` based on BFI message class. The file integrates with BFAD/FCS callbacks such as `bfa_cb_lps_*`, `bfa_cb_rport_*`, `bfa_cb_uf_recv_t`, `bfad_im_post_vendor_event`, and FCPIM LUN-mask updates.

The FC port module integrates with adapter attributes from the IOC, with the FCS layer for link notifications, with AEN delivery through BFAD, and with diagnostic modules to block normal port operations while destructive diagnostics are active.

## Risks

Most logic is asynchronous and stateful, so queue-full paths, cancellation paths, and IOC failure paths are high risk. An object may be active, queued for firmware space, queued for callback completion, or pending deletion; incorrect list membership or missed wait cancellation can leak resources or double-complete callbacks.

Several paths assume valid firmware behavior and use `WARN_ON` for unexpected statuses, tags, queue state, or unsupported message IDs. If firmware sends stale or malformed responses, tag checks and message tags mitigate some cases, but many paths still rely on consistent resource indexing.

Endianness conversion is scattered across firmware response parsing and statistics copying. Missed conversion would corrupt attributes, counters, D-port results, or request lengths.

Diagnostic and D-port operations alter port state and may conflict with normal enable/disable or link handling. The code contains explicit checks for disabled ports, loop topology, trunking, IOC operational state, PBC-disabled state, and diagnostic busy state; regressions in those guards could disrupt active fabric connectivity.

## Test and Build Signals

Useful build signal is a kernel build of the `bfa` SCSI driver with this file compiled, because this file touches many local headers, BFI message layouts, and state-machine prototypes. Warnings around pointer types, enum conversions, missing prototypes, and endian casts are especially relevant.

Runtime validation signals include successful PCI probe and BFA attach, firmware initialization, base-port link up/down notifications, lport FLOGI/FDISC completion, rport create/delete responses, unsolicited frame receipt, FCXP request completion, statistics get/clear completion or timeout behavior, IOC disable/recovery paths, and D-port/loopback/queue diagnostic completion callbacks.

Fault-injection or stress testing should cover request queue exhaustion, IOC failure while operations are pending, repeated enable/disable toggles, link flaps, resource reconfiguration that moves pool objects into unused queues, and cancellation of SGPG/FCXP/RPORT waits.
