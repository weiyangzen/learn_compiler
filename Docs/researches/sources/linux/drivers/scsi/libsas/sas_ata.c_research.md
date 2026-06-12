# Research: sources/linux/drivers/scsi/libsas/sas_ata.c

## Purpose

`sas_ata.c` bridges libsas domain devices to libata so SATA/STP devices behind SAS hosts and expanders can be discovered, reset, issued commands, power-managed, error-handled, and exposed with ATA-specific sysfs attributes.

## Important APIs/Data Structures

- Command path: `sas_ata_qc_issue()` converts an `ata_queued_cmd` into a `struct sas_task`; `sas_ata_task_done()` translates SAS completion status back into libata completion.
- Device setup/discovery: `sas_ata_init()`, `sas_discover_sata()`, `sas_probe_sata()`, and `sas_ata_add_dev()` allocate ATA host/port structures and register SATA devices found through SAS discovery.
- Error handling: `sas_ata_sched_eh()`, `sas_ata_end_eh()`, `sas_ata_strategy_handler()`, `sas_ata_eh()`, `sas_ata_schedule_reset()`, `sas_ata_wait_eh()`, and `sas_ata_device_link_abort()`.
- Reset/control: `sas_ata_hard_reset()`, `sas_ata_prereset()`, `smp_ata_check_ready_type()`, and `sas_execute_ata_cmd()`.
- ATA port operations: static `sas_sata_ops` supplies libata callbacks for reset, command issue, result taskfile fill, DMA mode, EH scheduling, and internal command cleanup.
- Sysfs attributes: `sas_ata_sdev_attr_group` exposes NCQ priority support and enablement for SATA-backed SCSI devices.

## Control Flow

Discovery calls `sas_ata_init()` for a SATA domain device, which allocates an `ata_host`, allocates/configures an `ata_port`, adds the transport port, and stores pointers in `dev->sata_dev`. `sas_discover_sata()` determines the ATA command set/class, fills the SAS remote PHY identify data, and notifies the low-level driver. `sas_probe_sata()` starts libata probing for SATA devices queued on a discovery list and fails devices whose links cannot be brought up.

When libata issues I/O, `sas_ata_qc_issue()` builds a SAS STP task from the ATA taskfile, maps ATAPI or data scatter/gather state, records the task in the queued command and optional SCSI command, and calls the low-level driver's `lldd_execute_task()` callback. Completion arrives in `sas_ata_task_done()`, which checks races against EH/frozen ports, copies ending FIS data, translates SAS task status into ATA error masks, completes the queued command, and frees the SAS task.

Reset and error handling integrate libata and libsas. Hard reset calls the low-level driver's I_T nexus reset, waits until the SATA device is ready, and reports the class to libata. The strategy handler disables SAS domain revalidation while libata EH runs for all SATA devices, schedules per-device asynchronous EH, waits for it, and then re-enables revalidation so deferred topology changes can be processed. Command-level EH separates SATA commands from the SCSI EH work queue and lets libata handle them.

## Dependencies

This file depends on libata, SCSI midlayer, SCSI transport SAS, libsas internal structures, asynchronous function scheduling, and low-level SAS driver callbacks such as `lldd_execute_task`, `lldd_abort_task`, `lldd_I_T_nexus_reset`, and optional `lldd_ata_set_dmamode`. Expander-based SATA discovery also depends on SMP helpers from `sas_expander.c`.

## Integration Points

- libata: implements `ata_port_operations`, uses ATA probing, reset, EH, NCQ priority, and taskfile/FIS conversion helpers.
- libsas discovery: called for directly attached and expander-attached SATA devices and contributes devices to `port->disco_list`.
- Low-level SAS drivers: execute, abort, reset, and optionally configure DMA mode for SAS tasks representing ATA commands.
- SCSI EH: coordinates SATA-specific handling with generic SAS/SCSI error recovery.
- Sysfs: exports SATA-only NCQ priority attributes through a SCSI device attribute group.

## Risks

- Completion and EH races are subtle: `qc->lldd_task`, `task->uldd_task`, `ASSIGN_SAS_TASK()`, frozen ATA ports, and `SAS_HA_FROZEN` must remain consistent.
- The internal abort path warns that low-level abort failures can leak SAS tasks; drivers must forget aborted ATA tasks reliably.
- Revalidation is intentionally disabled during ATA EH to avoid topology churn caused by resets. Missing re-enable paths would stall discovery, while premature revalidation can race libata recovery.
- Linkrate adjustment for expander-attached SATA devices changes PHY state through SMP; failures can prevent device discovery.
- Error translation from SAS status to ATA errors is approximate and may hide or overstate device faults.

## Test/Build Signals

- Requires `CONFIG_SCSI_SAS_ATA` and compatible ATA/SATA configuration.
- Build success validates libata and libsas symbol availability.
- Runtime signals include SATA discovery behind host and expander ports, ATAPI and disk I/O, NCQ commands, command completion with ending FIS, hard reset, hotplug/remove, suspend/resume, and libata EH under failing media/link conditions.
- Sysfs reads/writes of NCQ priority attributes should only be visible for SATA-backed SCSI devices.
