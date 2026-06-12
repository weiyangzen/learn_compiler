# Research: sources/linux/drivers/sh/pm_runtime.c

## Purpose
Installs a default runtime PM domain for SH platform devices using PM clock runtime operations and platform sleep operations.

## Important APIs/Data Structures
Defines `default_pm_domain`, `platform_bus_notifier`, and init function `sh_pm_runtime_init`.

## Control Flow
At `core_initcall`, the file registers a PM clock notifier on `platform_bus_type`. The notifier associates platform devices with `default_pm_domain`, whose ops are populated by `USE_PM_CLK_RUNTIME_OPS` and `USE_PLATFORM_PM_SLEEP_OPS`.

## Dependencies
Depends on runtime PM, generic PM domains, PM clock helpers, platform bus, SH clock headers, and initcall ordering.

## Integration Points
Applies to platform devices on SH by binding clock-based runtime PM behavior through the platform bus notifier. It is always built by `drivers/sh/Makefile`.

## Risks
Because this object is unconditional in the SH driver makefile, it must remain harmless for platforms without explicit devices using PM clocks. The notifier uses a NULL `con_ids` terminator, so it relies on default clock association semantics.

## Test/Build Signals
Build any SH driver configuration that includes this makefile. Runtime validation should check platform devices with PM clocks receive runtime PM clock ops, suspend/resume callbacks still work, and devices without clocks are unaffected.
