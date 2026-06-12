# Research: sources/linux/drivers/clocksource/Kconfig

## Purpose
Top-level clocksource/timer configuration menu that decides which generic and SoC-specific clocksource or clockevent drivers can be built.

## Important APIs/Data Structures
- config symbols: TIMER_OF, TIMER_ACPI, TIMER_PROBE, CLKSRC_I8253, CLKEVT_I8253, I8253_LOCK, OMAP_DM_SYSTIMER, CLKBLD_I8253, CLKSRC_MMIO, BCM2835_TIMER, BCM_KONA_TIMER, DAVINCI_TIMER
- selected dependencies: TIMER_PROBE, TIMER_OF, CLKSRC_MMIO, DW_APB_TIMER, MFD_SYSCON, STMP_DEVICE, TIMER_ACPI, ARM_ARCH_TIMER_OOL_WORKAROUND, MIPS_EXTERNAL_TIMER, IRQ_DOMAIN

## Control Flow
This file is declarative. Kconfig walks the symbols in order, enforces their `depends on` and `select` relationships, and uses the resulting `.config` state to decide which timer or clock code becomes reachable at build time.

## Dependencies
- depends on ACPI tables or ACPI-specific entry points when firmware, platform timer addresses, or errata data come from ACPI instead of DT
- Kconfig coupling: TIMER_PROBE, TIMER_OF, CLKSRC_MMIO, DW_APB_TIMER, MFD_SYSCON, STMP_DEVICE, TIMER_ACPI, ARM_ARCH_TIMER_OOL_WORKAROUND, MIPS_EXTERNAL_TIMER, IRQ_DOMAIN

## Integration Points
- controls which timer and clock support becomes selectable elsewhere in the kernel configuration menus

## Risks
- Build-time changes can silently remove hardware support or select incompatible timer backends, so regressions may only appear as missing drivers or link failures under certain defconfigs.

## Test/Build Signals
- Primary build signal is that Kconfig parses cleanly and exposes symbols such as TIMER_OF, TIMER_ACPI, TIMER_PROBE, CLKSRC_I8253, CLKEVT_I8253, I8253_LOCK, OMAP_DM_SYSTIMER, CLKBLD_I8253.
- Misconfiguration usually appears as missing timer options or downstream compile/link failures when expected dependencies are not selected.
