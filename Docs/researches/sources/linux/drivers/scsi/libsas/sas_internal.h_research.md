# Research: sources/linux/drivers/scsi/libsas/sas_internal.h

## Purpose
Defines libsas-internal declarations, small helper macros, inline topology helpers, ATA feature stubs, and cross-file contracts used by the libsas implementation files.

## Important APIs/Data Structures
Important definitions include `TO_SAS_TASK`, `ASSIGN_SAS_TASK`, `struct sas_phy_data`, the `sas_phy_event_fns` and `sas_port_event_fns` work-function tables, and declarations for discovery, registration, workqueue, SMP, task-management, ATA, phy, port, and SCSI host helpers. Inline helpers include SAS address matching, `sas_fail_probe`, `sas_fill_in_rphy`, `sas_phy_set_target`, `sas_alloc_device`, and `sas_put_device`. When `CONFIG_SCSI_SAS_ATA` is disabled, this header supplies no-op or error-returning ATA stubs plus a one-time notice for unsupported SATA discovery.

## Control Flow
This header does not execute a standalone flow; it wires the control flow among libsas modules. SCSI commands store their active `struct sas_task` in `host_scribble` through the macros. Device allocation initializes topology list nodes, krefs, and completion locks. RPHY filling maps libsas domain-device types to SCSI transport identity fields. ATA conditionals choose either real ATA integration functions or fallback stubs at compile time.

## Dependencies
Depends on SCSI core headers, SCSI SAS transport, public `scsi/libsas.h`, `scsi/sas_ata.h`, and Linux runtime PM. It assumes public libsas structures such as `struct sas_ha_struct`, `struct asd_sas_phy`, `struct asd_sas_port`, `struct domain_device`, `struct ex_phy`, and `struct sas_task` are defined by included headers.

## Integration Points
Every listed libsas C file includes this header. It exposes `sas_register_phys`/`sas_unregister_phys` for `sas_init.c`, port formation APIs for event handlers, SCSI recovery APIs for the transport template, task allocation APIs for command submission, SMP helpers for remote phy control, and ATA hooks for SATA devices behind SAS. The inline RPHY/device helpers form the bridge between libsas domain topology and the SCSI transport class.

## Risks
Because this header defines shared contracts rather than implementation, incorrect prototypes or inline semantics can break multiple subsystems at once. The `host_scribble` task mapping assumes exclusive ownership of that SCSI command field. ATA stubs intentionally compile without SATA support but change runtime behavior to discovery failure for SATA devices. Address comparisons cast SAS addresses through `SAS_ADDR`, so byte order expectations must stay consistent across callers.

## Test/Build Signals
Build coverage should include `CONFIG_SCSI_SAS_ATA=y` and `CONFIG_SCSI_SAS_ATA=n` to verify both real ATA declarations and fallback stubs. Compile success of all libsas objects is the main signal for prototype consistency. Runtime signals include correct RPHY identification, no stale task pointers in SCSI commands, and the expected notice when SATA devices are seen with ATA support disabled.
