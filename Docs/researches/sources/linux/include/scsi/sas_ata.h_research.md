# Research: sources/linux/include/scsi/sas_ata.h

## Purpose
`sas_ata.h` declares the SAS-to-ATA integration helpers that allow libsas to manage SATA and STP devices behind SAS controllers. It provides real implementations when `CONFIG_SCSI_SAS_ATA` is enabled and harmless stubs otherwise.

## Important APIs/Data Structures
- `dev_is_sata()` classifies `domain_device` instances as SATA, pending SATA, port multiplier, or port multiplier port devices.
- `sas_ata_schedule_reset()` and `sas_ata_device_link_abort()` coordinate SATA error handling and reset.
- `sas_execute_ata_cmd()` sends an ATA FIS through a SAS domain device, optionally forcing a phy.
- `smp_ata_check_ready_type()` maps ATA readiness checks through SMP/libata.
- `sas_ata_sdev_attr_group` exposes SAS ATA SCSI-device attributes when enabled.

## Control Flow
When SAS ATA support is enabled, libsas can detect SATA-class domain devices, route ATA commands through STP, and delegate readiness/reset behavior to libata-aware helpers. When disabled, classification always returns false and the operational helpers become no-op or success-returning stubs, allowing non-ATA SAS builds to compile unchanged.

## Dependencies
The header depends on `linux/libata.h` and `scsi/libsas.h`. The enabled code path depends on libata objects such as `ata_link` and SAS `domain_device`.

## Integration Points
This is the coupling point between libsas topology management and libata EH/device management. It is used by SAS drivers and libsas code that need to treat SATA devices differently from SSP/SMP devices.

## Risks
The stub path returns success for `sas_execute_ata_cmd()` and readiness checks, so callers must be guarded by `dev_is_sata()` or configuration expectations. Reset and abort coordination is sensitive because SAS EH and ATA EH can both be active for the same device.

## Test/Build Signals
Build signals should cover both `CONFIG_SCSI_SAS_ATA=y` and disabled configurations. Runtime signals include SATA device detection behind SAS, STP command execution, link abort/reset scheduling, and presence of the SAS ATA device attribute group.
