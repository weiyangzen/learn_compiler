# Research: sources/linux/drivers/clocksource/Makefile

## Purpose
Kbuild manifest that maps `CONFIG_*` timer and clocksource selections to the object files that implement them.

## Important APIs/Data Structures
- object selection rules: CONFIG_TIMER_OF->timer-of.o, CONFIG_TIMER_PROBE->timer-probe.o, CONFIG_ATMEL_PIT->timer-atmel-pit.o, CONFIG_ATMEL_ST->timer-atmel-st.o, CONFIG_ATMEL_TCB_CLKSRC->timer-atmel-tcb.o, CONFIG_X86_PM_TIMER->acpi_pm.o, CONFIG_CS5535_CLOCK_EVENT_SRC->timer-cs5535.o, CONFIG_CLKSRC_JCORE_PIT->jcore-pit.o, CONFIG_SH_TIMER_CMT->sh_cmt.o, CONFIG_SH_TIMER_MTU2->sh_mtu2.o, CONFIG_RENESAS_OSTM->renesas-ostm.o, CONFIG_SH_TIMER_TMU->sh_tmu.o

## Control Flow
This file has build-graph rather than runtime flow. Kbuild evaluates each `obj-$(CONFIG_...)` assignment, selects the matching objects, and folds them into the final driver archive.

## Dependencies
- depends on ACPI tables or ACPI-specific entry points when firmware, platform timer addresses, or errata data come from ACPI instead of DT
- build dependencies are expressed entirely through `CONFIG_*`-gated object lists

## Integration Points
- directly controls whether the referenced objects are linked into the driver subtree

## Risks
- Build-time changes can silently remove hardware support or select incompatible timer backends, so regressions may only appear as missing drivers or link failures under certain defconfigs.

## Test/Build Signals
- Primary build signal is whether the expected objects are compiled and linked when their `CONFIG_*` selectors are enabled.
- Regressions usually show up as undefined references, missing probe code, or a driver never appearing in the built image.
