# Research: sources/linux/drivers/power/Kconfig

## Purpose
Defines the top-level power-driver Kconfig fan-out for board reset/poweroff, power sequencing, and power supply subsystems.

## Important APIs/Data Structures
The file contains `source` statements for `drivers/power/reset/Kconfig`, `drivers/power/sequencing/Kconfig`, and `drivers/power/supply/Kconfig`. It exports no C APIs or data structures itself; its data model is the Kconfig menu dependency tree.

## Control Flow
Kconfig processing reaches this file from the driver menu and then includes the three subsystem Kconfig files. Each subordinate file contributes symbols that later control object inclusion in Makefiles.

## Dependencies
It depends on the Kconfig language and the presence of the three referenced subsystem Kconfig files.

## Integration Points
This is the integration point that makes reset, sequencing, and supply symbols visible under `drivers/power`. It must stay aligned with `drivers/power/Makefile`, which builds the same subdirectories by config symbol.

## Risks
Removing or renaming a `source` line hides a whole subsystem from configuration even if its Makefile entries remain. Misalignment with the Makefile can produce symbols that configure but never build or directories that never become configurable.

## Test/Build Signals
Build signals are `make menuconfig`/`olddefconfig` visibility for the three power submenus and successful Kconfig parsing. A direct check is that enabling `POWER_RESET`, `POWER_SEQUENCING`, or `POWER_SUPPLY` exposes the corresponding subordinate choices.
