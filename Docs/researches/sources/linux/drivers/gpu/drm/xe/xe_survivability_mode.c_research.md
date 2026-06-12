# Research: sources/linux/drivers/gpu/drm/xe/xe_survivability_mode.c

## Purpose
Implements boot and runtime survivability mode, a reduced-function recovery path for firmware flash and telemetry after boot or runtime firmware failures.

## Important APIs/Data Structures
Exports `xe_survivability_mode_is_requested()`, `xe_survivability_mode_is_boot_enabled()`, `xe_survivability_mode_boot_enable()`, and `xe_survivability_mode_runtime_enable()`. It manages `struct xe_survivability`, PCODE scratch-register snapshots, admin-only `survivability_mode` sysfs, and optional `survivability_info` attributes.

## Control Flow
Request detection accepts supported DGFX non-VF Battlemage+ devices if configfs requests survivability or PCODE boot status indicates failure. Boot enable populates scratch info, rejects critical v1 breadcrumbs, marks boot type, creates sysfs, initializes HECI GSC/VSEC/NVM-if-FDO/I2C, and avoids normal card bring-up. Runtime enable populates info, creates sysfs, marks runtime type, and declares the device wedged with vendor recovery.

## Dependencies
Depends on PCI/sysfs/kobject APIs, configfs survivability attribute, root tile MMIO and PCODE scratch definitions, HECI GSC, VSEC, NVM, I2C, device wedging, and SR-IOV mode checks.

## Integration Points
Probe code can enter boot survivability before normal DRM card setup; runtime error handling can enter runtime survivability and notify userspace through wedged state and sysfs.

## Risks
The mode is restricted by platform checks and PCODE breadcrumb version. Linked-list traversal of aux scratch registers trusts firmware-provided offsets within bounded register IDs; incorrect breadcrumbs can hide or misreport telemetry.

## Test/Build Signals
Test configfs-forced mode, PCODE non-critical and critical failures, v1 versus v2 breadcrumbs, FDO-enabled NVM init, sysfs visibility, runtime wedge declaration, and unsupported platform/VF rejection.
