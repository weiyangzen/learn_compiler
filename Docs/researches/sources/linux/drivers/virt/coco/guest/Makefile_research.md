# Research: sources/linux/drivers/virt/coco/guest/Makefile

## Purpose
Builds the shared confidential-computing guest TSM report and measurement modules.

## Important APIs/Data Structures
`obj-$(CONFIG_TSM_REPORTS) += tsm_report.o` with `tsm_report-y := report.o` builds the configfs report provider. `obj-$(CONFIG_TSM_MEASUREMENTS) += tsm-mr.o` builds the sysfs measurement-register helper.

## Control Flow
Kbuild emits `tsm_report.o` when report support is enabled and emits `tsm-mr.o` when measurement support is enabled.

## Dependencies
Depends on the symbols from `guest/Kconfig`, plus exported APIs consumed by provider drivers in SEV, TDX, and Arm CCA sources.

## Integration Points
Provider drivers call `tsm_report_register()`/`tsm_report_unregister()` from `report.o`; TDX calls `tsm_mr_create_attribute_group()`/`tsm_mr_free_attribute_group()` from `tsm-mr.o`.

## Risks
Object naming hides the source name for reports (`report.o` becomes `tsm_report.o`), so module/debug naming can differ from source expectations. Missing symbols will surface as link errors only when provider combinations are built.

## Test/Build Signals
Build tests should verify report and measurement symbols independently and together, including module builds for providers selecting them.
