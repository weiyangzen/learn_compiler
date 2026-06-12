# Research: sources/linux/drivers/virt/coco/sev-guest/Kconfig

## Purpose
Defines the AMD SEV guest driver option for SEV-SNP firmware communication and attestation support.

## Important APIs/Data Structures
`config SEV_GUEST` is a tristate prompt defaulting to module. It depends on `AMD_MEM_ENCRYPT` and selects `TSM_REPORTS`.

## Control Flow
When enabled, the build includes `sev-guest.o` and shared TSM report support. The driver provides a userspace PSP/SNP communication interface.

## Dependencies
Requires AMD memory encryption support and configfs-backed TSM reports.

## Integration Points
Sourced from top-level CoCo Kconfig and built by the local Makefile. The module name is documented as `sev-guest`.

## Risks
Defaulting to module may include the driver in more AMD memory-encryption builds, so runtime gating in the driver is important.

## Test/Build Signals
Configuration tests should verify `SEV_GUEST=m` by default when dependencies are met and that it selects `TSM_REPORTS`.
