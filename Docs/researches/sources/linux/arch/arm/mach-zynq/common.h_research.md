# Research: sources/linux/arch/arm/mach-zynq/common.h

## Purpose
- Declares the shared entry points, state, and inline helpers for the machine directory.
- It is declarative rather than imperative: the file defines interfaces and constants that sibling implementation files rely on.

## Important APIs/Data Structures
- Key C-visible routines are `zynq_early_slcr_init, zynq_slcr_cpu_stop, zynq_slcr_cpu_start, zynq_slcr_cpu_state_read, zynq_slcr_cpu_state_write, zynq_slcr_get_device_id, zynq_cpun_start, zynq_pm_late_init`.
- Important structures or typed globals include `smp_operations`.
- Important constants/macros include `__MACH_ZYNQ_COMMON_H__`.

## Control Flow
- Headers do not execute directly; their control effect is through preprocessor guards and through the declarations they make available to including translation units.
- Consumers typically include this header before calling `zynq_early_slcr_init, zynq_slcr_cpu_stop, zynq_slcr_cpu_start, zynq_slcr_cpu_state_read, zynq_slcr_cpu_state_write, and 3 more` or using `__MACH_ZYNQ_COMMON_H__`.

## Dependencies
- No direct evidence was extracted from the file for this section.

## Integration Points
- Within the scoped file set, sibling users include `sources/linux/arch/arm/mach-tegra/hotplug.c, sources/linux/arch/arm/mach-tegra/platsmp.c, sources/linux/arch/arm/mach-tegra/tegra.c, sources/linux/arch/arm/mach-zynq/common.c, and 3 more`, which means this header is part of the shared contract inside this machine directory.
- It integrates by exporting `zynq_early_slcr_init, zynq_slcr_cpu_stop, zynq_slcr_cpu_start, zynq_slcr_cpu_state_read, zynq_slcr_cpu_state_write, zynq_slcr_get_device_id, and 2 more` to the sibling C or assembly files.

## Risks
- These declarations are a shared ABI inside the directory, so changing a macro layout or prototype signature can desynchronize multiple C and assembly files at once.

## Test/Build Signals
- The file does not embed a dedicated test harness; validation comes from successful compilation, boot on matching hardware, and whether its registered callbacks are exercised.
