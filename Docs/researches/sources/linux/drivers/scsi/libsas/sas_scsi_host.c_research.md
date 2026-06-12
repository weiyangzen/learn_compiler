# Research: sources/linux/drivers/scsi/libsas/sas_scsi_host.c

## Purpose
Provides libsas glue between SCSI midlayer commands, SAS tasks, SATA passthrough through libata, error handling, task management functions, device/target lifecycle hooks, and firmware-provided SAS address loading.

## Important APIs/Data Structures
Key exported APIs include `sas_queuecommand`, `sas_get_local_phy`, `sas_eh_abort_handler`, `sas_eh_device_reset_handler`, `sas_eh_target_reset_handler`, `sas_scsi_recover_host`, `sas_ioctl`, `sas_target_alloc`, `sas_sdev_configure`, `sas_change_queue_depth`, `sas_bios_param`, `sas_execute_internal_abort_single`, `sas_execute_internal_abort_dev`, `sas_abort_task_set`, `sas_clear_task_set`, `sas_lu_reset`, `sas_query_task`, `sas_abort_task`, `sas_sdev_init`, `sas_target_destroy`, and `sas_request_addr`. Important structures include `struct sas_task`, `struct task_status_struct`, `struct domain_device`, SCSI `struct scsi_cmnd`, HA error queues, and `enum task_disposition`.

## Control Flow
Normal command submission maps the SCSI target to a domain device, rejects gone devices, routes SATA commands to libata, otherwise allocates an SSP task, fills LUN, scatter-gather, direction, and completion callback fields, then calls `lldd_execute_task`. Completion translates SAS task status into SCSI result codes, copies sense data when needed, frees the task, and calls `scsi_done`. Error handling freezes libsas completion ownership, separates commands that already completed, attempts task abort/query, escalates through LU recovery, I_T nexus reset, target/device reset, port nexus clear, HA nexus clear, and finally drains or finishes all remaining commands. Internal abort and TMF execution allocate slow tasks with timers, wait for completion, retry up to three times, and interpret SAS/TMF status. Target/device hooks map `sas_rphy` objects back to `domain_device` instances, hold krefs, set queue depth, delegate SATA behavior, and release references on target destruction.

## Dependencies
Depends on SCSI core, SCSI error handling, block request aborts, firmware loading, hex parsing, libata SAS helpers, SAS transport APIs, `sas_internal.h`, `scsi_sas_internal.h`, `scsi_transport_api.h`, and `scsi_priv.h`. Hardware execution and recovery depend heavily on LLDD callbacks in `struct sas_domain_function_template`.

## Integration Points
`sas_domain_attach_transport` in `sas_init.c` installs `sas_scsi_recover_host` as the transport error strategy. Low-level drivers call or expose these helpers through their `scsi_host_template`. ATA integration is delegated to libata for queueing, ioctl, device configuration, EH, and abort paths. Port and topology integration uses `sas_find_dev_by_rphy`, `sas_get_local_phy`, `sas_put_device`, and `sas_device_set_phy` behavior supplied elsewhere in libsas.

## Risks
Completion versus error-handler races are central: `SAS_HA_FROZEN`, `done_lock`, and `host_scribble` task ownership must remain consistent or commands can complete twice or leak tasks. Recovery escalation touches device, port, and HA-wide state, so overly broad recovery can disrupt unrelated I/O. SATA devices intentionally take different paths through libata; treating them like SSP devices would corrupt EH semantics. Slow-task timeout handling depends on LLDD callbacks honoring completion and abort contracts.

## Test/Build Signals
Build signals include linkage with SCSI midlayer, libata conditional helpers, firmware APIs, and exported libsas symbols. Runtime signals include successful SSP I/O completion with correct SCSI status/sense, SATA command delegation, queue-depth configuration, target kref lifetime, firmware `sas_addr` parsing, abort and reset handler outcomes, internal TMF retries/timeouts, and clean `scsi_eh_flush_done_q` completion after recovery.
