# Research: sources/linux/drivers/soc/samsung/exynos-pmu.c

## Purpose
Provides the Exynos PMU core driver: raw PMU access helpers, system powerdown register programming, PMU regmap/syscon registration, child device creation, and GS101 CPU hotplug/cpuidle firmware hint handling.

## Important APIs/Data Structures
- `struct exynos_pmu_context` stores device, SoC PMU data, PMU regmaps, CPU PM lock, hotplug bitmap, and suspend/reboot flags.
- Global `pmu_base_addr` backs `pmu_raw_readl()` and `pmu_raw_writel()`.
- `exynos_sys_powerdown_conf()` applies SoC PMU config tables and callbacks for target powerdown modes.
- `exynos_get_pmu_regmap()` and `exynos_get_pmu_regmap_by_phandle()` export regmap lookup helpers.
- GS101 helpers manage CPU_INFORM hints, interrupt generator masks, CPU PM notifier, CPU hotplug callbacks, and reboot notifier.

## Control Flow
Probe maps the PMU resource, allocates context, gets match data, and creates either a secure SMC-backed regmap or a normal syscon regmap. It stores global context, runs optional SoC PMU init, adds MFD children such as `exynos-clkout`, and if the SoC data requests CPU PM handling, sets up the GS101 pmu-intr-gen regmap, initializes online CPUs, registers hotplug states, CPU PM notifier, and reboot notifier. Powerdown configuration is later driven by callers invoking `exynos_sys_powerdown_conf()`.

## Dependencies
Depends on platform MMIO, regmap/syscon, MFD core, CPU hotplug, CPU PM notifiers, reboot notifiers, OF phandles, and SoC-specific PMU data including GS101 secure access helpers.

## Integration Points
OF compatibles include Google GS101 PMU and many Samsung Exynos PMU variants. Other drivers obtain the PMU regmap through exported helpers or syscon phandles. ARM-specific data files provide PMU config tables used by `exynos_sys_powerdown_conf()`.

## Risks
Global context means only one PMU instance is effectively supported. GS101 CPU PM paths use raw spinlocks and notifier ordering; missed flags during suspend/reboot/hotplug can confuse firmware idle handshakes. Secure PMU regmap setup depends on correct access tables and SMC helpers.

## Test/Build Signals
Build with `CONFIG_EXYNOS_PMU` and relevant SoC data. Runtime signals include syscon/regmap availability, MFD child creation, successful PMU init callbacks, working exported regmap lookups, and stable CPU hotplug/cpuidle on GS101.
