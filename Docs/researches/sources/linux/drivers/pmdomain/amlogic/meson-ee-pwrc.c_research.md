# Research: sources/linux/drivers/pmdomain/amlogic/meson-ee-pwrc.c

## Purpose
`meson-ee-pwrc.c` implements Amlogic Meson Everything-Else power domains controlled through AO and HHI syscon registers. It manages top-level sleep/isolation bits, memory power-down bits, resets, and clocks for VPU, Ethernet, audio, NNA, ISP, USB, PCIe, GE2D, and related domains across Meson8/GX/AXG/G12A/SM1 families.

## Important APIs/Data Structures
Static SoC descriptions use `struct meson_ee_pwrc_top_domain`, `struct meson_ee_pwrc_mem_domain`, `struct meson_ee_pwrc_domain_desc`, and `struct meson_ee_pwrc_domain_data`. Runtime state uses `struct meson_ee_pwrc_domain` wrapping `generic_pm_domain`, reset array, clocks, and copied descriptor, plus `struct meson_ee_pwrc` holding AO/HHI regmaps and onecell data.

## Control Flow
Probe gets match data, allocates domains and xlate arrays, resolves the HHI regmap from the parent syscon and AO regmap from `amlogic,ao-sysctrl`, copies each descriptor, initializes resets and clocks, calls `pm_genpd_init()`, and registers an OF onecell provider. Power-off sets top sleep, powers down memory slices, enables isolation, delays, and disables clocks. Power-on clears top sleep, clears memory power-down bits, asserts resets, clears isolation, deasserts resets, and enables clocks. Shutdown powers off any domains that are still on according to their status callback.

## Dependencies
The driver depends on regmap/syscon, OF match data, generic PM-domain OF providers, reset-control arrays, bulk clock APIs, micro/millisecond delays, and Meson dt-binding power IDs.

## Integration Points
Device-tree compatible strings select a SoC domain table. Consumers use onecell `power-domains` indexes defined in the dt-binding headers. Reset and clock resources are acquired from the provider device and applied to domains that declare expected counts.

## Risks
Power sequencing is hardware-sensitive: changing sleep, memory, isolation, reset, and clock order can hang display, video, or bus blocks. Reset and clock counts are only warned on mismatch, so partial descriptions may still run with degraded sequencing. The VPU bootloader-on special case marks domains always-on and pre-enables clocks to keep clock accounting synchronized. Shutdown forcibly powers off active domains with status callbacks, which can surprise firmware or late consumers.

## Test/Build Signals
Build with `CONFIG_MESON_EE_PM_DOMAINS` and variants for each compatible table. Runtime tests should verify onecell indexes, status detection, VPU bootloader-on behavior, clock/reset acquisition warnings, consumer attach/detach cycles, power-gate register transitions, and clean shutdown behavior.
