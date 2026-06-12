# Research: sources/linux/drivers/devfreq/Kconfig

## Purpose

This Kconfig file defines the generic devfreq framework, its governors, and the in-tree SoC-specific devfreq drivers and event drivers. It is the build-time policy surface for dynamic voltage and frequency scaling outside cpufreq.

## Important APIs/Data Structures

- Key symbols include `PM_DEVFREQ`, governors such as `DEVFREQ_GOV_SIMPLE_ONDEMAND`, `DEVFREQ_GOV_PERFORMANCE`, `DEVFREQ_GOV_POWERSAVE`, `DEVFREQ_GOV_USERSPACE`, `DEVFREQ_GOV_PASSIVE`, and platform drivers such as `ARM_EXYNOS_BUS_DEVFREQ`, `ARM_IMX8M_DDRC_DEVFREQ`, `ARM_RK3399_DMC_DEVFREQ`, and others.
- The `source "drivers/devfreq/event/Kconfig"` inclusion is important because event-device support is part of the same configuration tree.

## Control Flow

Build-time flow starts with `PM_DEVFREQ`, which selects `PM_OPP` and enables the generic framework. Individual governor symbols then control policy plugins, and platform-specific symbols pull in the concrete drivers and the event sources they require via `select` dependencies.

## Dependencies

- OPP framework support and many architecture-specific symbols.
- The devfreq event subconfiguration under `drivers/devfreq/event/Kconfig`.

## Integration Points

- Drives object selection in `drivers/devfreq/Makefile`.
- Shapes which governors are available to the generic devfreq core and which hardware drivers can register with it.

## Risks

- Many platform entries use `select` on governors and event sources; an incorrect dependency graph can force in drivers or policies unexpectedly.
- Because the framework is generic, configuration mistakes can show up as missing governors rather than obvious build failures.

## Test/Build Signals

- Build signal: enabling specific governor and SoC symbols should cause the matching objects in `drivers/devfreq/Makefile` to be built without unresolved dependencies.
- Runtime signal: the expected governor names and per-device devfreq instances should appear only when the relevant symbols are enabled.

