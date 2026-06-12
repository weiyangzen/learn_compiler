# Research: sources/linux/drivers/scsi/bfa/bfa_svc.h

## Purpose

`bfa_svc.h` declares the service-layer resource models and APIs used by the BFA Fibre Channel adapter driver. It is the shared contract for modules implemented in `bfa_svc.c`: scatter-gather page allocation, FC exchange packets, remote ports, unsolicited frames, logical port services, FC port configuration/state, FAA query, diagnostics, and D-port operations.

The header is primarily structural. It defines resource limits, DMA sizing macros, state-machine event enums, module state containers, callback types, public service entry points, and helper macros that map from `struct bfa_s` to per-service modules.

## Important APIs and Data Structures

Scatter-gather page support is described by `BFA_SGPG_*` limits and `struct bfa_sgpg_mod_s`, with wait entries in `struct bfa_sgpg_wqe_s` and individual pages in `struct bfa_sgpg_s`. Public APIs are `bfa_sgpg_malloc`, `bfa_sgpg_mfree`, `bfa_sgpg_winit`, `bfa_sgpg_wait`, and `bfa_sgpg_wcancel`.

FCXP support uses `struct bfa_fcxp_mod_s` for resource pools, `struct bfa_fcxp_s` for one exchange, `struct bfa_fcxp_req_info_s` and `struct bfa_fcxp_rsp_info_s` for wire metadata, and `struct bfa_fcxp_wqe_s` for allocation waiters. Callback typedefs include SG address/length providers and send/allocation completion callbacks. Public APIs allocate, wait for, cancel, send, discard, free, and inspect request/response buffers.

RPORT support defines `struct bfa_rport_mod_s`, `struct bfa_rport_info_s`, `enum bfa_rport_event`, and `struct bfa_rport_s`. The public contract creates rports, marks them online, updates speed, handles firmware ISR traffic, performs resource reconfiguration, and exposes callback hooks implemented by upper layers.

UF support defines `BFA_UF_*` limits, `struct bfa_uf_s`, `struct bfa_uf_buf_s`, and `struct bfa_uf_mod_s`. APIs register a receive handler, process ISR messages, reconfigure resources, and return a consumed unsolicited frame to the module.

LPS support defines `enum bfa_lps_event`, `struct bfa_lps_s`, and `struct bfa_lps_mod_s`. APIs allocate/delete lport service objects, issue FLOGI/FDISC/logout operations, set N2N PID, translate between firmware tags and PIDs, and expose completion callbacks for upper layers.

FC port support defines the link-notification and port state-machine event enums, `struct bfa_fcport_ln_s`, `struct bfa_fcport_trunk_s`, and the large `struct bfa_fcport_s`. The public API covers attach/init/ISR, enable/disable, speed/topology/hard-ALPA/max-frame-size configuration, attributes, events, PBC-disabled checks, QoS/trunk/ratelimit queries, stats get/clear, beaconing, BB credit recovery, and D-port state toggles.

Diagnostics are represented by `enum bfa_dport_sm_event`, `struct bfa_dport_s`, `struct bfa_fcdiag_qtest_s`, `struct bfa_fcdiag_lb_s`, and `struct bfa_fcdiag_s`. Public APIs cover the diagnostic interrupt path, loopback tests, queue tests, loopback busy checks, D-port enable/disable/start/show, and FAA query.

## Control Flow

The header models a fixed-pool driver architecture. Each resource module owns arrays and queues rather than dynamically allocating objects on every operation. Macros such as `BFA_FCXP_MOD`, `BFA_RPORT_MOD`, `BFA_UF_MOD`, `BFA_LPS_MOD`, `BFA_FCPORT_MOD`, and `BFA_FCDIAG_MOD` standardize access from the parent BFA object.

Allocation APIs generally return an object from a free queue, transition the object's state machine, and later return it to the module pool. Wait-entry structures allow callers to be resumed when resource pools or firmware request queues become available.

ISR APIs form the reverse path: firmware messages are delivered to the matching service module, decoded by message ID, and converted into state-machine events or upper-layer callbacks. Several callback typedefs in this header make that boundary explicit.

FC port and D-port declarations expose explicit event enums. The implementation can therefore keep state transition logic private while still making the state-bearing structures visible to other driver code that needs attributes, flags, and callback slots.

## Dependencies

The header includes `bfa_cs.h` and `bfi_ms.h`, and it refers to many BFA/BFI types declared elsewhere: `struct bfa_s`, `struct bfa_iocfc_cfg_s`, `struct bfa_meminfo_s`, `struct bfi_msg_s`, `struct bfa_mem_dma_s`, `struct bfa_mem_kva_s`, `struct fchs_s`, FC WWN and port attribute types, diagnostic result types, and kernel `struct list_head`.

It depends on BFI message layout constants for DMA sizing and scatter-gather page math, especially `BFI_MEM_DMA_NSEGS`, `BFI_MEM_NREQS_SEG`, `BFI_SGPG_DATA_SGES`, and firmware buffer structures.

## Integration Points

This header is consumed by BFA core modules, the BFAD Linux driver layer, FCS code, FCP initiator code, and firmware interrupt dispatch code. It defines the service API surface that lets higher layers request logical-port login, rport firmware creation, FCXP frame exchange, port configuration, diagnostics, and unsolicited-frame receipt without embedding firmware message details directly.

The callback declarations are integration contracts. Examples include FCXP send completion, FCXP allocation completion, UF receive notification, lport login/logout completion, rport online/offline and QoS notifications, and diagnostic completion callbacks.

The memory macros and `*_MEM_*` accessors are integration points for the BFA memory planner. The service modules tell the core how much KVA/DMA memory they need, and the implementation later claims those segments through the module structures declared here.

## Risks

Because the header exposes concrete internal structures, changes to fields can have broad compile-time and runtime impact across the BFA driver. Reordering or changing semantics in resource objects can break state-machine implementation, callback code, debug paths, or memory sizing.

The resource limit macros affect DMA memory allocation and firmware capability assumptions. Raising limits without adjusting firmware or memory-segment math could overrun pools; lowering them could starve legitimate workloads.

Several helper macros assume valid tags and power-of-two resource sizing, such as `BFA_RPORT_FROM_TAG`. Callers must preserve those invariants or tag-to-object mapping can select the wrong resource.

Callback signatures must remain consistent with the implementation and upper layers. Mismatches here are high risk because many completions are asynchronous and may run in callback queues rather than directly in interrupt context.

## Test and Build Signals

Primary build signal is successful compilation of all BFA driver objects that include this header, especially `bfa_svc.c`, BFAD driver files, FCS files, and FCP initiator files. Header-level regressions should surface as missing fields, type mismatches, callback signature mismatches, or invalid macro expansion.

Runtime signals include successful resource sizing during BFA attach, correct queue initialization, valid tag-to-object mapping for FCXP/RPORT/LPS/UF resources, proper FC port attribute reporting, and successful delivery of callbacks matching the typedefs in this header.

Boundary tests should exercise configured minimum and maximum resources for SGPG, FCXP, RPORT, UF, and LPS pools; firmware resource reconfiguration; and asynchronous callback completion paths for both direct FCS mode and queued non-FCS mode.
