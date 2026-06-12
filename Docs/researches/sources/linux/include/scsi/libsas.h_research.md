# Research: sources/linux/include/scsi/libsas.h

## Purpose
`libsas.h` defines the common Serial Attached SCSI host library used by SAS low-level drivers. It models SAS domains, expanders, phys, ports, tasks, discovery work, and the callback template through which libsas drives hardware.

## Important APIs/Data Structures
- Domain topology is represented by `struct domain_device`, `struct expander_device`, `struct ex_phy`, `struct sata_device`, and `struct ssp_device`.
- Host topology is represented by `struct sas_ha_struct`, `struct asd_sas_phy`, and `struct asd_sas_port`.
- Work/event wrappers include `struct sas_work`, `struct asd_sas_event`, `struct sas_discovery_event`, and `struct sas_discovery`.
- Task submission uses `struct sas_task` with protocol-specific unions for ATA, SMP, SSP, and internal abort commands plus `struct task_status_struct` for completion status.
- `struct sas_domain_function_template` defines LLDD callbacks for port formation, device discovery/removal, task execution, task management, nexus reset, ATA mode setup, phy control, and GPIO.
- `LIBSAS_SHT_BASE` provides a reusable `scsi_host_template` initializer fragment for libsas drivers.

## Control Flow
LLDDs register a `sas_ha_struct` with `sas_register_ha()`, report phy and port events via `sas_notify_phy_event()` and `sas_notify_port_event()`, and let libsas schedule discovery and revalidation work. SCSI commands enter through `sas_queuecommand()`, become `sas_task` instances, are executed by the LLDD `lldd_execute_task()` callback, and complete through `task_done`. Error handling escalates through abort task, abort task set, LU reset, target reset, nexus reset, and internal abort helpers.

## Dependencies
This header depends on SAS protocol definitions from `sas.h`, SCSI command/device/transport headers, libata for SATA/STP devices, Linux PCI/list/workqueue/timer/kref/scatterlist infrastructure, and block request helpers.

## Integration Points
`libsas.h` connects LLDD hardware event reporting to SCSI host registration, SAS transport sysfs objects, libata for SATA devices behind SAS, and SCSI EH callbacks. `SHOST_TO_SAS_HA()`, `sdev_to_domain_dev()`, and `cmd_to_domain_dev()` are key adapters between SCSI objects and SAS topology nodes.

## Risks
Discovery and error handling are distributed across workqueues, lists, krefs, and device state bits, so lifetime races are a major risk. Task status mappings must distinguish SAM statuses from transport failures. SATA devices behind SAS need coordination with libata EH, and internal abort tasks must not collide with normal command completion.

## Test/Build Signals
Build signals include SAS LLDDs using `LIBSAS_SHT_BASE` and the domain function template. Runtime signals include host registration, phy/port event handling, expander discovery, SATA/STP probing, SSP command completion, SMP management, queue-depth changes, ioctl routing, and SCSI EH reset paths.
