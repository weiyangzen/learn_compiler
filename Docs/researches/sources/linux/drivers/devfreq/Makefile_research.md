# Research: sources/linux/drivers/devfreq/Makefile

## Purpose

This Makefile is the build manifest for the devfreq framework, its governors, and the in-tree platform drivers and event-driver subdirectory. It maps devfreq Kconfig symbols to concrete objects.

## Important APIs/Data Structures

- Core objects are `devfreq.o` and `devfreq-event.o`.
- Governor objects are conditionally built from `governor_simpleondemand.o`, `governor_performance.o`, `governor_powersave.o`, `governor_userspace.o`, and `governor_passive.o`.
- Platform drivers such as `exynos-bus.o`, `hisi_uncore_freq.o`, `imx-bus.o`, `imx8m-ddrc.o`, `mtk-cci-devfreq.o`, `rk3399_dmc.o`, `sun8i-a33-mbus.o`, and `tegra30-devfreq.o` are all gated individually.
- `obj-$(CONFIG_PM_DEVFREQ_EVENT) += event/` brings in the event-driver subtree.

## Control Flow

At build time, enabling `PM_DEVFREQ` pulls in the generic core, enabling governor symbols adds the policy modules, and enabling SoC-specific symbols adds the matching driver objects. Event support is split so that both the generic `devfreq-event.o` helper and the `event/` subtree are built only when requested.

## Dependencies

- The symbols defined in `drivers/devfreq/Kconfig` and `drivers/devfreq/event/Kconfig`.
- Standard kbuild object-selection rules.

## Integration Points

- Bridges the devfreq Kconfig matrix into the actual compiled framework and drivers.
- Reflects the layering implied by the subsystem: core framework, optional event support, governors, then hardware drivers.

## Risks

- Incorrect conditionals here can produce subtle runtime gaps, such as a built driver with its governor omitted or an event driver without generic event-framework support.
- Because many pieces are modular and orthogonal, mistakes are easy to miss until a specific hardware configuration is exercised.

## Test/Build Signals

- Build signal: each enabled governor or driver symbol should add exactly the expected object to the build.
- Runtime signal: available governors, event devices, and hardware devfreq drivers should match the Makefile’s conditional object list.
