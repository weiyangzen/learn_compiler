# Research: sources/linux/drivers/scsi/libsas/sas_phy.c

## Purpose
Implements libsas phy event handlers and registration/unregistration of SAS transport phy class devices for each host adapter phy.

## Important APIs/Data Structures
Main entry points are `sas_register_phys`, `sas_unregister_phys`, and the exported `sas_phy_event_fns` table. Event handlers cover `PHYE_LOSS_OF_SIGNAL`, `PHYE_OOB_DONE`, `PHYE_OOB_ERROR`, `PHYE_SPINUP_HOLD`, `PHYE_RESUME_TIMEOUT`, and `PHYE_SHUTDOWN`. Important state is carried in `struct asd_sas_phy`: `error`, `event_nr`, `port_phy_el`, `port`, `ha`, frame locks, primitive locks, `suspended`, `enabled`, `in_shutdown`, and the associated transport `struct sas_phy`.

## Control Flow
Registration iterates over `sas_ha->num_phys`, initializes each low-level phy's locks and counters, allocates a transport `sas_phy`, populates initiator/target protocols, address, identifier, and unknown link rates, then adds it to the transport class. On partial failure it deletes and frees already-added phys. Event handlers clear error state or deform ports on link loss, retry OOB errors with hard resets for early failures, disable the phy after repeated OOB failures, release spinup hold through `lldd_control_phy`, cancel stale resume timeouts if the phy returned, and disable a shutdown phy.

## Dependencies
Depends on `sas_internal.h`, SCSI host and SAS transport APIs, transport class allocation/add/delete/free functions, and low-level driver callbacks in `struct sas_domain_function_template`, especially `lldd_control_phy`.

## Integration Points
`sas_init.c` calls `sas_register_phys` and `sas_unregister_phys` during HA lifecycle. Event allocation/queueing paths use `sas_phy_event_fns` to dispatch phy events into these handlers. Port teardown is delegated to `sas_deform_port` in `sas_port.c`, while low-level hardware actions are delegated through the registered LLDD control callback.

## Risks
The OOB error counter controls when a phy is reset versus disabled, so changes can alter recovery behavior under marginal links. Event handlers run in workqueue context and mutate shared phy/port state, so they rely on surrounding libsas locking and work serialization. Registration rollback must delete and free only phys that reached the transport layer. Resume-timeout handling must not deform a port after the low-level driver has already reported the phy resumed.

## Test/Build Signals
Build signals are successful linkage with SCSI SAS transport class APIs and LLDD callback types. Runtime signals include one transport phy per HA phy in sysfs, clean registration rollback under injected allocation failures, hard reset attempts after OOB errors, phy disable after repeated errors, spinup-hold release commands, and correct port deformation on loss-of-signal or shutdown events.
