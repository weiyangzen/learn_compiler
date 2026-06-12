# Research: sources/linux/drivers/pinctrl/intel/Makefile

## Purpose
This Makefile maps Intel pinctrl Kconfig symbols to the object files built for each Intel SoC/PCH driver and shared library. It is the build integration point for all files in `drivers/pinctrl/intel`.

## Important APIs/Data Structures
The file uses standard kernel `obj-$(CONFIG_...) += ...` assignments. Shared objects include `pinctrl-intel.o`, `pinctrl-intel-platform.o`, and `pinctrl-tangier.o`. SoC-specific objects include Bay Trail, Cherryview, Alder Lake, Broxton, Cannon Lake, Cedar Fork, and many other platform drivers.

## Control Flow
There is no runtime control flow. During Kbuild evaluation, enabled `CONFIG_PINCTRL_*` symbols append the corresponding object to the directory build list. Library objects are included when selected by SoC Kconfig symbols.

## Dependencies
The Makefile depends on symbol definitions from `drivers/pinctrl/intel/Kconfig` and `Kconfig.tng`. Correct linking depends on Kconfig selecting shared helper objects before SoC files reference their exported symbols.

## Integration Points
This file ties user/build configuration to compiled C files. For this work item, it maps `CONFIG_PINCTRL_BAYTRAIL` to `pinctrl-baytrail.o`, `CONFIG_PINCTRL_CHERRYVIEW` to `pinctrl-cherryview.o`, `CONFIG_PINCTRL_ALDERLAKE` to `pinctrl-alderlake.o`, `CONFIG_PINCTRL_BROXTON` to `pinctrl-broxton.o`, `CONFIG_PINCTRL_CANNONLAKE` to `pinctrl-cannonlake.o`, and `CONFIG_PINCTRL_CEDARFORK` to `pinctrl-cedarfork.o`.

## Risks
Missing or misspelled object mappings make Kconfig options ineffective. Stale mappings can compile removed files or omit new platform support. Shared library mappings must remain aligned with Kconfig `select` rules or module link errors can occur.

## Test/Build Signals
Signals include successful kernel builds for selected Intel pinctrl symbols and expected object inclusion visible in verbose Kbuild output or generated module lists.
