# Research: sources/linux/drivers/soc/vt8500/Makefile

## Purpose
Connects the WonderMedia/VIA SoC information Kconfig option to its object file.

## Important APIs/Data Structures
Contains one kbuild rule: `obj-$(CONFIG_WMT_SOCINFO) += wmt-socinfo.o`.

## Control Flow
There is no runtime behavior. Kbuild includes `wmt-socinfo.o` only when `CONFIG_WMT_SOCINFO` is enabled.

## Dependencies
Depends on the `CONFIG_WMT_SOCINFO` symbol from the neighboring Kconfig and standard kbuild object selection.

## Integration Points
Builds the VT8500/WonderMedia SoC bus identity driver.

## Risks
The file is minimal; future additional VT8500 SoC drivers require new object rules.

## Test/Build Signals
With `CONFIG_WMT_SOCINFO=y`, the compiler should build `sources/linux/drivers/soc/vt8500/wmt-socinfo.c` into `wmt-socinfo.o`.
