# Research: sources/linux/drivers/scsi/libsas/sas_init.c

## Purpose
Initializes the libsas transport layer and provides shared host-adapter lifecycle, task/event allocation, SAS address hashing, transport class callbacks, phy control helpers, and suspend/resume coordination.

## Important APIs/Data Structures
Key exported APIs include `sas_register_ha`, `sas_unregister_ha`, `sas_alloc_task`, `sas_alloc_slow_task`, `sas_free_task`, `sas_hash_addr`, `sas_phy_enable`, `sas_phy_reset`, `sas_prep_resume_ha`, `sas_resume_ha`, `sas_resume_ha_no_sync`, `sas_suspend_ha`, `sas_domain_attach_transport`, `sas_alloc_event`, and `sas_free_event`. Important state includes the `sas_task_cache` and `sas_event_cache` slab caches, `struct sas_phy_data` stored in `sas_phy->hostdata`, `struct sas_function_template sft`, and `dev_attr_phy_event_threshold`.

## Control Flow
Module init creates slab caches for `struct sas_task` and `struct asd_sas_event`; module exit destroys them. Host registration initializes HA locks, queues, discovery state, hash address, and event thresholds, registers phys and ports, then creates ordered event and discovery workqueues with rollback on failure. Host unregistration disables events, deforms ports, drains work, and destroys queues. Phy sysfs callbacks enqueue reset/enable work into the libsas workqueue, drain it synchronously, and use runtime PM around the operation. Suspend disables event intake, blocks SCSI requests, posts suspend discovery events, and drains work; resume waits for suspended phys, times out missing ones, unblocks requests, drains or defers work, and injects broadcast events for expanders.

## Dependencies
Depends on Linux module, slab, workqueue, runtime PM, SCSI host/device, SCSI SAS transport, libsas ATA helpers, `sas_internal.h`, and `scsi_sas_internal.h`. Most hardware actions are delegated through `struct sas_domain_function_template` callbacks such as `lldd_control_phy` and `lldd_execute_task`.

## Integration Points
`sas_domain_attach_transport` binds libsas class callbacks to low-level SAS drivers and installs `sas_scsi_recover_host` as the SCSI error-handler strategy. It calls `sas_register_phys` from `sas_phy.c`, `sas_register_ports` from `sas_port.c`, `sas_smp_handler`/SMP helpers, ATA reset helpers, discovery work draining, and SCSI request blocking/unblocking. Event allocation is consumed by phy and port notification paths through the function tables declared in `sas_internal.h`.

## Risks
Registration rollback must exactly mirror partial setup or the transport can leak class devices or workqueues. Event shutdown is concurrency-sensitive because it clears `SAS_HA_REGISTERED` while work drainers may still run. Phy reset/enable paths deliberately move sysfs operations into libsas workqueue context; bypassing that pattern can race discovery or ATA error handling. Event burst throttling can disable a noisy phy, so threshold changes affect availability.

## Test/Build Signals
Build signals include successful `libsas` linkage against SCSI transport, ATA stubs or ATA support, and exported symbols. Runtime signals include successful host registration/unregistration, visible SAS phys and ports in sysfs, `phy_event_threshold` reads/writes with a lower bound of 32, working sysfs phy reset/enable operations, event burst shutdown messages, and suspend/resume paths that unblock SCSI requests after phys return or time out.
