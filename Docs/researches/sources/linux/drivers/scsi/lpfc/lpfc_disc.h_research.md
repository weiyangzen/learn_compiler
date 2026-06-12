# Research: sources/linux/drivers/scsi/lpfc/lpfc_disc.h

## Purpose

`lpfc_disc.h` defines the LPFC discovery data model for Fibre Channel remote nodes and discovery worker events. It provides the constants, state values, event values, flags, and structures used by the driver's discovery state machine, transport registration logic, device-loss handling, and diagnostic reporting.

The header is declarative. It does not implement discovery, but it defines the node state vocabulary that implementation files use to move remote ports through login, PRLI, mapped, unmapped, recovery, and removal flows.

## Important APIs And Data Structures

Top-level discovery constants include `FC_MAX_HOLD_RSCN`, `FC_MAX_NS_RSP`, `FC_MAXLOOP`, and `LPFC_DISC_FLOGI_TMO`. These set bounds for deferred RSCNs, NameServer response size, loop devices, and FLOGI timeout behavior.

`enum lpfc_work_type` identifies work events queued to discovery or worker processing, including online/offline transitions, warm start, kill, ELS retry, device loss, fast-path management events, HBA reset, and port recovery. `struct lpfc_work_evt` wraps those events with a list node and two generic arguments.

`struct lpfc_fast_path_event` embeds `struct lpfc_work_evt`, a vport pointer, and a union of event payload types for SCSI check condition, queue depth, generic SCSI, fabric, and read-check-error events. The payload structures are forward-declared here and defined elsewhere.

`struct lpfc_nodelist` is the central remote-node structure. It contains:

- List linkage and service parameters.
- Port and node WWNs.
- A node spinlock.
- Discovery flags, FC D_ID, last ELS command, role/type bits, FC4 capability bits, RPI/XRI/SID fields, max frame and class data.
- Retry and protocol capability metadata for FCP, NVME, VMID, NSLER, first burst, and encryption.
- Timers, HBA/vport/transport pointers, ELS retry and device-loss work events, reference count, pending command accounting, active RRQ bitmap, and FC4 PRLI tracking.
- `save_flags` for conditions that keep an ndlp alive during special teardown or recovery waits.
- `fc4_xpt_flags` for SCSI/NVME transport registration state.

Related structures include `struct lpfc_node_rrqs`, which tracks active RRQ XRI bits, `struct lpfc_node_rrq`, which represents a pending RRQ for a node and vport, and `struct lpfc_enc_info`, which stores encryption status and CNSA level.

The macro `lpfc_ndlp_check_qdepth(phba, ndlp)` checks whether a node's command queue depth is below the configured maximum XRI count.

Important enums and defines:

- `enum lpfc_fc4_xpt_flags`: transport registration flags such as `NLP_XPT_REGD`, `SCSI_XPT_REGD`, `NVME_XPT_REGD`, and `NVME_XPT_UNREG_WAIT`.
- `enum lpfc_nlp_save_flags`: persistence conditions such as waiting for LOGO or DA_ID completion.
- Node type bits such as `NLP_FC_NODE`, `NLP_FABRIC`, `NLP_FCP_TARGET`, `NLP_NVME_TARGET`, and discovery-service roles.
- FC4 type bits `NLP_FC4_FCP` and `NLP_FC4_NVME`.
- Node flag bits in `enum lpfc_nlp_flag`, covering login/ELS in-flight state, RSCN and recovery conditions, devloss, default RPI cleanup, authentication, first burst, and valid RPI state.
- Node states `NLP_STE_UNUSED_NODE` through `NLP_STE_NPR_NODE`, plus `NLP_STE_FREED_NODE`.
- Node events `NLP_EVT_RCV_PLOGI` through `NLP_EVT_DEVICE_RECOVERY`, plus `NLP_EVT_NOTHING_PENDING`.

## Control Flow

The comments document the intended discovery state-machine flow. Nodes start as unused, then move through PLOGI, ADISC, REG_LOGIN, PRLI, LOGO, mapped, unmapped, or NPR states depending on link, RSCN, and ELS outcomes.

For link up or RSCN handling, existing mapped and unmapped nodes are moved to ADISC or PLOGI processing lists. Discovery starts a bounded number of ADISC requests, advances completions through the state machine, and starts more work as slots free. When ADISC is done, PLOGI processing follows similarly. On successful PRLI and binding, nodes become mapped; otherwise they may remain unmapped. At the end of discovery or RSCN processing, nodes should settle on mapped or unmapped lists.

For link down, nodes on ADISC, PLOGI, unmapped, or mapped lists receive device recovery events. If link-down or devloss timers expire, affected nodes receive removal events. Delayed ELS retries and devloss handling are represented by `lpfc_work_evt` members embedded in `struct lpfc_nodelist`.

The header also supports fast-path-to-worker handoff. Fast-path code can package events in `struct lpfc_fast_path_event`, including SCSI and fabric payloads, and queue them as `LPFC_EVT_FASTPATH_MGMT_EVT`.

## Dependencies

The structures depend on Linux kernel list, timer, spinlock, kref, atomic, wait queue, and bitmap types. They also depend on Fibre Channel protocol types such as `struct serv_parm`, `struct lpfc_name`, D_ID values, and transport objects such as `struct fc_rport`.

LPFC-specific dependencies include `struct lpfc_hba`, `struct lpfc_vport`, `struct lpfc_nvme_rport`, SLI4 maximum XRI configuration, and discovery implementation files that manage node lifetimes and state transitions.

NVME and SCSI integration is visible through role bits, transport registration flags, local/remote port pointers, and FC4 PRLI state. Encryption and VMID fields connect discovery results to later I/O and transport behavior.

## Integration Points

`lpfc_debugfs.c` consumes this header directly when dumping node state in the `nodelist` debugfs file. It maps `nlp_state` values to readable labels, prints WWNs, D_ID, RPI, flags, type bits, encryption state, reference count, outstanding I/O, FC4 transport flags, and deferred event markers.

Discovery implementation files such as HBA discovery and NPort discovery logic use these definitions as their shared contract for node state transitions. ELS, mailbox, SCSI, NVME, and transport-registration paths all rely on `struct lpfc_nodelist` fields to decide whether a remote port is logged in, mapped, pending recovery, or eligible for I/O.

The work-event structures integrate with asynchronous worker processing. Embedded events in `struct lpfc_nodelist` let an individual node schedule ELS retry, device loss, or recovery work while preserving a pointer back to node and vport context.

## Risks

`struct lpfc_nodelist` is a high-fanout shared structure. Changes to field semantics, flags, or state values can affect discovery, transport registration, debugfs reporting, recovery, and I/O admission. Because flags are bit numbers rather than masks in `enum lpfc_nlp_flag`, callers must use the correct bit operations.

Node lifetime is reference-counted and also influenced by timers, worker events, transport registration, and `save_flags`. Mismanaging any of these can lead to premature node free, leaked nodes, or device-loss waits that never complete.

State and event constants are part of a larger state machine. Adding a state or event requires updates in transition tables, debug output, and any code that assumes `NLP_STE_MAX_STATE` or `NLP_EVT_MAX_EVENT`.

Outstanding I/O accounting and queue-depth checks depend on HBA XRI configuration. Incorrect command-depth updates can either block valid I/O or allow overcommit of adapter exchange resources.

## Test And Build Signals

Build signals are broad because this header is included by discovery, ELS, debugfs, SCSI, and NVME code. A successful LPFC build verifies that all forward declarations and structure fields remain compatible with consumers.

Runtime signals include stable link-up discovery, RSCN handling, link-down recovery, devloss timeout behavior, FCP/NVME transport registration and unregistration, and correct `nodelist` debugfs output. Focused tests should exercise PLOGI, ADISC, REG_LOGIN, PRLI, LOGO, mapped/unmapped transitions, and device removal paths, because those are the state and event names defined here.
