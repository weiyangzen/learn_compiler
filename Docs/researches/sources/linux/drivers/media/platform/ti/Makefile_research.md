# Research: sources/linux/drivers/media/platform/ti/Makefile

## Purpose
This Makefile includes TI media platform subdirectories in the kernel build.

## Important APIs/Data Structures
It unconditionally descends into `am437x/`, `cal/`, `vpe/`, `davinci/`, `j721e-csi2rx/`, `omap/`, and `omap3isp/` with `obj-y +=` directory entries. The actual object inclusion is controlled by each subdirectory Makefile and Kconfig symbol.

## Control Flow
During Kbuild traversal, each listed subdirectory is visited. For this work item, `am437x/Makefile` controls the VPFE object and `cal/Makefile` controls the CAL composite object.

## Dependencies
This file depends on subdirectory Makefiles existing and on their Kconfig symbols being defined by `drivers/media/platform/ti/Kconfig` and sourced child Kconfig files.

## Integration Points
It is the build aggregation point for the TI media platform subtree. It does not itself select drivers; it delegates that decision to per-directory build rules.

## Risks
Because the directories are always traversed, syntax errors in subdirectory Makefiles can affect builds even when a specific driver is disabled. Adding a new TI media platform directory requires both this Makefile and Kconfig source wiring.

## Test/Build Signals
The main signal is that enabling any TI media driver reaches the correct subdirectory and builds only objects gated by their symbols. `make drivers/media/platform/ti/` style subtree builds exercise this path.
