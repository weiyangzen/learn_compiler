# Research: sources/linux/arch/arm/mach-spear/spear1310.c

## Purpose
This file registers the DT machine descriptor for SPEAr1310 and adds one extra static IO mapping for its RAS group before chaining into the common SPEAr13xx mapping. It also registers a simple CPU frequency platform device during machine init.

## Important APIs/Data Structures
Important pieces are `spear1310_dt_init()`, the compatibility list `spear1310_dt_board_compat[]`, the `spear1310_io_desc[]` map table, and the `DT_MACHINE_START(SPEAR1310_DT, ...)` descriptor using `spear13xx_smp_ops`, `spear1310_map_io()`, `spear13xx_timer_init()`, and `spear_restart()`.

## Control Flow
Boot-time machine selection via DT triggers `spear1310_map_io()`, which installs the extra 16 MiB RAS mapping and then calls `spear13xx_map_io()`. Later `spear1310_dt_init()` registers the `"spear-cpufreq"` platform device so CPU frequency support can bind.

## Dependencies
It depends on common SPEAr13xx helpers from `generic.h` and `spear.h`, the ARM mapping APIs, and the expectation that the extra RAS window should be statically mapped at the documented VA. The platform device name assumes a matching cpufreq driver elsewhere.

## Integration Points
This file is the SPEAr1310-specific wrapper around the family-common timer, SMP, restart, and map-IO code in `spear13xx.c` and `platsmp.c`. It adds the one SoC-specific mapping those common files do not know about.

## Risks
Static mappings are always sensitive to overlap and size assumptions. The implicit dependency on an external `"spear-cpufreq"` driver also means init can silently succeed even if no consumer binds later.

## Test/Build Signals
Build signals are successful descriptor registration and map-table compilation. Runtime confirmation includes correct boot on `"st,spear1310*"` DTs, visible cpufreq device registration, and functioning family-common SMP/timer behavior.
