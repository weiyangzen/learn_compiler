# Research: sources/linux/drivers/scsi/lpfc/lpfc_nportdisc.c

## Purpose
Implements the lpfc NPort discovery state machine and the ELS handlers that move remote ports through Fibre Channel login, authentication, PRLI, mapped/unmapped, recovery, and removal states. It coordinates PLOGI, ADISC/PDISC, PRLI, LOGO/PRLO, REG_LOGIN, RPI resume/unregister, RSCN recovery, and transport role updates for FCP and NVMe.

## Important APIs/Data Structures
The public entry point is `lpfc_disc_state_machine`. Other externally visible helpers are `lpfc_check_sparm` and `lpfc_els_abort`. Important static helpers include `lpfc_rcv_plogi`, `lpfc_rcv_padisc`, `lpfc_rcv_logo`, `lpfc_rcv_prli_support_check`, `lpfc_rcv_prli`, `lpfc_disc_set_adisc`, `lpfc_release_rpi`, and many per-state/per-event transition functions. Core data structures are `struct lpfc_vport`, `struct lpfc_hba`, `struct lpfc_nodelist`, `struct lpfc_iocbq`, `struct lpfc_dmabuf`, `struct serv_parm`, `ADISC`, `PRLI`, `struct lpfc_nvme_prli`, `LPFC_MBOXQ_t`, and the `lpfc_disc_action` function-pointer table indexed by `nlp_state` and `NLP_EVT_*`.

## Control Flow
`lpfc_disc_state_machine` takes a node reference, logs the incoming state/event, indexes `lpfc_disc_action[(state * NLP_EVT_MAX_EVENT) + evt]`, runs the transition handler, logs the resulting state, and drops the reference. PLOGI receive validates WWNs and service parameters, handles point-to-point timing and link config, unregisters stale SLI4 RPIs, issues REG_LOGIN, and defers PLOGI ACC until registration completes. ADISC/PDISC receive validates WWNN/WWPN and may resume SLI4 RPI before ACC. PRLI receive and completion update FCP/NVMe initiator/target roles, first-burst, NSLER, FC4 type, and transport rport roles. LOGO/PRLO handling sends ACC, aborts or delays work, invalidates NVMET hosts when needed, unregisters nodes, and moves nodes to NPR. Recovery/removal handlers abort outstanding ELS I/O, preserve RSCN-driven discovery when appropriate, clear flags, unreg RPI, or drop nodes.

## Dependencies
Depends on Linux list, timer, spinlock, kref, SCSI transport FC rport role APIs, and FC ELS structures. It includes lpfc hardware, SLI/SLI4, discovery, SCSI, NVMe, vport, debugfs, logging, and common prototype headers. It calls mailbox builders from `lpfc_mbox.c`, memory pools from `lpfc_mem.c`, ELS issue/response helpers, SLI abort/cancel helpers, namespace commands, NVMe localport/target helpers, vport state helpers, and debug trace/logging facilities.

## Integration Points
This file is the convergence point for asynchronous ELS completions, unsolicited ELS receives, mailbox completions, link-down recovery, RSCN rediscovery, devloss removal, NPIV restricted-login behavior, point-to-point mode, fabric controller/name-server flows, FCP transport registration, and NVMe/NVMET role discovery. The state-machine result controls which node list a remote port belongs to and whether upper layers see it as mapped target, unmapped initiator/fabric node, NPR node, or freed node.

## Risks
State transitions are highly coupled to reference counts, delayed timers, node flags, and mailbox/ELS ownership. PLOGI collision, deferred PLOGI ACC, REG_LOGIN completion, and LOGO storms can run concurrently with recovery or removal. SLI3/SLI4 differences around RPI registration, resume, and abort paths are easy to break. RSCN handling intentionally avoids disrupting discovery unless unloading, so clearing `FC_RSCN_DEFERRED` or node flags incorrectly can lose rediscovery. FCP/NVMe role and FC4 type updates affect transport registration and I/O exposure.

## Test/Build Signals
Build with lpfc FCP, NVMe initiator, NVMET, NPIV, SLI3, and SLI4 coverage. Behavioral tests should cover PLOGI receive/completion, PLOGI collision, invalid service parameters, point-to-point negotiation, ADISC success/failure, RPI resume failure, PRLI FCP and NVMe role combinations, restricted NPIV login rejection, LOGO/PRLO storms, REG_LOGIN failure including RPI-full, device recovery under RSCN, devloss removal, and final mapped/unmapped/NPR transitions with debug traces enabled.
