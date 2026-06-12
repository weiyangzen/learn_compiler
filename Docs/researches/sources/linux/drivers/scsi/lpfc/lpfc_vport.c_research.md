# Research: sources/linux/drivers/scsi/lpfc/lpfc_vport.c

## Purpose
`lpfc_vport.c` implements NPIV virtual port lifecycle management for the lpfc driver. It creates, enables, disables, deletes, and enumerates virtual Fibre Channel ports, including VPI allocation, service parameter acquisition, WWN validation, fabric login/discovery startup, LOGO/DA_ID cleanup, SCSI transport integration, and reference handling.

## Important APIs/Data Structures
`lpfc_vport_set_state()` synchronizes lpfc internal vport state with `struct fc_vport` transport state. `lpfc_alloc_vpi()` and the private `lpfc_free_vpi()` allocate/free VPI bits from `phba->vpi_bmask` and maintain SLI-4 `vpi_used`.

`lpfc_vport_create()` is the main creation entry point. It allocates a VPI and lpfc port, reads service parameters with `lpfc_vport_sparm()`, validates and installs WWNN/WWPN values, initializes sysfs/debugfs attributes, sets FC-4 support, wires `fc_vport->dd_data`, and starts SLI-4 VPI initialization or FDISC discovery when possible. `lpfc_vport_disable()` dispatches to private disable/enable helpers. `lpfc_vport_delete()` performs synchronous teardown.

`lpfc_create_vport_work_array()` and `lpfc_destroy_vport_work_array()` build a stable array of non-unloading vports with `scsi_host_get()` references for worker iteration.

## Control Flow
Creation rejects unsupported SLI revisions, disabled NPIV, and NVMET target mode. It allocates VPI and instance numbers, creates the lpfc port object, reads service parameters through a blocking mailbox, overlays transport-provided WWNs, validates IEEE WWN format and uniqueness, and attaches the vport to the FC transport. For SLI-4, it either calls `lpfc_sli4_init_vpi()` if the physical VFI is registered or marks `FC_VPORT_NEEDS_INIT_VPI` and leaves the vport linkdown. If the link and fabric are usable, enabled vports start discovery through `lpfc_initial_fdisc()`; otherwise they become linkdown, disabled, unsupported, or failed.

Disable sends NPIV LOGO when possible, stops host I/O, cleans RPIs, stops timers, unregisters RPIs/default RPIs, unregisters VPI, and marks the vport disabled. Enable checks link/topology, sets loading state, handles deferred INIT_VPI, marks need for REG_VPI, and restarts FDISC if fabric supports NPIV.

Deletion rejects physical ports and static vports outside driver unload. It sets unloading, may wait for creation/discovery states to settle, takes an early SCSI host reference, removes sysfs/debugfs state, optionally sends DA_ID to the name server, issues fabric LOGO if VPI is registered, waits for discovery quiescence, removes FC/SCSI hosts, stops I/O and timers, unregisters RPIs/VPI unless driver unload owns cleanup, frees the VPI, removes the vport from the HBA list, and drops host references.

## Dependencies
The file depends on Linux block, DMA, IDR, interrupt, kthread, PCI, slab, spinlock, and signal primitives; SCSI core and FC transport APIs; and many lpfc subsystems including mailbox, discovery, ELS, CT nameserver, debugfs, sysfs attributes, logging, and SLI-4 VPI operations.

## Integration Points
It is directly called by the FC transport for vport create/delete/disable operations. It integrates with SCSI host lifetime, lpfc discovery and fabric login, mailbox service parameter reads, SLI-4 VPI registration, FDMI/SmartSAN attributes, and HBA-wide port lists used by workers.

## Risks
Lifecycle ordering is the main risk. Deletion has multiple SCSI host references and one path comments that unreg_vpi completion performs `scsi_host_put()`, so mismatched error paths can leak or over-release references. Discovery waits are time-bounded and can return with fabric cleanup incomplete. Static vport and driver-unload interactions depend on load flags. VPI bit accounting is protected by `hbalock`, but creation error paths must free VPI and destroy partially initialized ports consistently.

## Test/Build Signals
Build signals include successful lpfc compilation with FC transport support. Runtime signals include creating vports only when NPIV is enabled, correct rejection of duplicate/invalid WWNs, successful SLI-4 INIT_VPI/FDISC, clean disable/enable cycles, delete returning only after FC/SCSI removal and cleanup, no VPI leaks in `vpi_used`, and no host reference warnings during module unload.
