# Research: sources/linux/drivers/s390/scsi/zfcp_scsi.c

## Purpose
Implements zfcp's interface to the Linux SCSI midlayer and Fibre Channel transport class: SCSI command submission, device setup, error handling, host registration, FC statistics, remote-port registration, and DIF/DIX capability reporting.

## Important APIs/Data Structures
Important module parameters are `queue_depth`, `dif`, `dix`, and `allow_lun_scan`. Core callbacks are collected in `zfcp_scsi_host_template` and `zfcp_transport_functions`. Exported zfcp entry points include `zfcp_scsi_adapter_register`, `zfcp_scsi_adapter_unregister`, `zfcp_scsi_schedule_rport_register`, `zfcp_scsi_schedule_rport_block`, `zfcp_scsi_schedule_rports_block`, `zfcp_scsi_rport_work`, `zfcp_scsi_set_prot`, `zfcp_scsi_dif_sense_error`, `zfcp_scsi_shost_update_config_data`, and `zfcp_scsi_shost_update_port_data`. `struct zfcp_scsi_req_filter` scopes request-list cleanup for LUN or target reset.

## Control Flow
SCSI device initialization finds the zfcp port by FC remote port WWPN, rejects removal races under `zfcp_sysfs_port_units_mutex`, checks manually configured units unless NPIV scanning is allowed, initializes latency accounting, and starts LUN ERP reopen. `queuecommand` checks FC rport readiness and zfcp LUN state, then submits with `zfcp_fsf_fcp_cmnd`. Abort and reset handlers send FSF abort or task-management requests, wait for completion, and clear old command pointers from the request list on successful task management. Adapter registration allocates a `Scsi_Host`, fills transport limits, updates QDIO/protection settings, and calls `scsi_add_host`.

## Dependencies
Depends on the SCSI midlayer, FC transport, QDIO sizing, zfcp ERP/FSF helpers, debug tracing, request-list helpers, adapter/port/unit structures, and zfcp sysfs attribute-group declarations.

## Integration Points
This file is the bridge from zfcp CCW/FSF internals into generic SCSI and FC sysfs. It registers FC rports for `struct zfcp_port`, queues scans for configured units, exposes BSG hooks through `zfcp_transport_functions`, and updates FC host data from FSF exchange-config and exchange-port-data payloads.

## Risks
Abort handling relies on `abort_lock` to avoid races between late completions and error recovery. Task-management cleanup mutates request `data` pointers while iterating the adapter request list. NPIV and manual LUN configuration paths differ, so `allow_lun_scan` changes discovery semantics. DIF/DIX support shrinks scatter-gather limits when enabled and depends on adapter feature bits and data-div status.

## Test/Build Signals
Build with zfcp, SCSI FC transport, and QDIO support. Runtime signals include successful host add/remove, command queueing under blocked/unblocked rport states, abort/LUN reset/target reset/host reset behavior, rport add/delete work, FC stats reset/read, and DIF/DIX mode negotiation.
