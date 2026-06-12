# Research: sources/linux/drivers/soc/tegra/pmc.c

## Purpose

This file is the NVIDIA Tegra Power Management Controller driver. It provides early PMC register access, platform probe takeover, powergate and generic power-domain support, CPU powergate helpers, I/O pad deep-power-down and voltage control, suspend/restart/power-off programming, wake-event IRQ domains, PMC clocks, USB sleepwalk regmap access, reset reason sysfs, and SoC-specific PMC capability tables.

## Important APIs/data structures

- `struct tegra_pmc`: global PMC state including MMIO apertures, SoC descriptor, TrustZone-only access mode, suspend timings, powergate bitmap, pinctrl/IRQ/clock state, wake bitmaps, reboot notifier, and syscore hooks.
- `struct tegra_pmc_soc`: per-SoC descriptor for powergates, CPU gate mapping, I/O pads, pin descriptors, wake events, reset strings, register layout, and operation hooks.
- `struct tegra_powergate`: generic PM domain wrapper for a hardware power partition with clocks and resets.
- `tegra_pmc_readl()` and `tegra_pmc_writel()`: register accessors that switch between direct MMIO and SMC calls when PMC is TrustZone-only.
- Exported APIs: `devm_tegra_pmc_get()`, `tegra_pmc_powergate_power_on/off()`, legacy `tegra_powergate_power_on/off()`, clamp removal helpers, sequence power-up helpers, CPU power helpers, and I/O pad power helpers.
- Provider subsystems: genpd powergate/core domains, pinctrl/pinconf for I/O pads, IRQ domain for wake events, clock provider for PMC clock outputs/blink, regmap for USB sleepwalk registers, and debugfs `powergate`.

## Control flow

`tegra_pmc_early_init()` runs early, maps the PMC registers, selects the SoC descriptor from the OF match table, detects TrustZone-only access on relevant SoCs, marks valid legacy powergates available, and applies interrupt polarity configuration. This gives early platform code access before the platform device probes.

`tegra_pmc_probe()` parses suspend timing properties, remaps the main/wake/aotag/scratch apertures, registers reboot and sys-off handlers, caches the optional `pclk` rate with a clock notifier, initializes wake bitmaps and SoC hooks, configures thermal reset, creates reset sysfs attributes, registers pinctrl/regmap/genpd/IRQ/clock providers, swaps the early mapping for the devm mapping under lock, initializes Tegra suspend support, applies wake filters, and exposes debugfs powergate state.

Powergate flows assert resets, toggle partition power, temporarily reduce and enable clocks, remove clamps, deassert resets, handle Tegra210 MBIST workaround when needed, then restore/disable clocks. Genpd wraps these sequences for device-tree power-domain consumers, while legacy exported APIs operate on still-available bitmap entries.

Wake handling differs by generation. Tegra210-style wake events manipulate `PMC_WAKE*_MASK/LEVEL/STATUS`. Tegra186-and-later use AOWAKE registers, maintain level/dual-edge/software-status bitmaps, program wake levels during syscore suspend, capture wake status during resume, and replay mapped IRQs through hard IRQ work.

## Dependencies

The driver depends on OF platform/resource APIs, clocks and clock providers, reset controls, generic PM domains and OPP, pinctrl/pinconf, irqdomain hierarchy, syscore, reboot/sys-off handlers, regmap, debugfs, SMCCC for secure PMC access, Tegra public fuse/common/PMC headers, and Tegra clock MBIST workaround support.

## Integration points

Device-tree compatibles from Tegra20 through Tegra264 select `struct tegra_pmc_soc` tables. Power-domain child nodes under `powergates` and `core-domain` become genpd providers. Other drivers use `devm_tegra_pmc_get()` or exported legacy symbols for powergates and I/O pads. Regulator couplers call `tegra_pmc_core_domain_state_synced()` to decide when core voltage scaling is safe. Suspend code uses `tegra_pmc_get/set/enter_suspend_mode()`. Wake IRQ users map PMC wake events through the hierarchical IRQ domain. Pinctrl consumers configure I/O pad low-power mode and voltage.

## Risks

The global singleton and early-to-probe mapping handoff make ordering delicate. Legacy and genpd powergate APIs are intentionally separated by clearing bits when domains are registered; mistakes can allow two owners for one partition. Secure PMC access depends on scratch-register probing and SMC availability. Wake handling has 32 kHz synchronization delays and dual-edge polarity flipping, which are easy to regress. `tegra_pmc_core_domain_state_synced()` affects regulator safety; marking it too early can permit unsafe voltage drops. Large SoC tables are hardware ABI and vulnerable to wrong IDs, offsets, wake IRQs, or reset-source strings.

## Test/build signals

Build coverage comes from Tegra SoC configs plus PM, pinctrl, IRQ domain, clock, regmap, and generic PM domain options. Runtime signals include successful `tegra-pmc` probe, valid reset reason/level sysfs on supported SoCs, populated PMC clock provider, working genpd power-domain attachment, `debugfs` powergate output, correct wake-source IRQ replay after SC7/LP0, and regulator logs showing core domain sync. Errors such as failed wake register mapping, failed PM domain setup, SMC failures, or powergate timeout logs indicate integration issues.
