# Research: sources/linux/drivers/iio/health/Makefile

## Purpose
This Makefile maps IIO health sensor Kconfig symbols to driver objects.

## Important APIs/Data Structures
- `obj-$(CONFIG_AFE4403) += afe4403.o`
- `obj-$(CONFIG_AFE4404) += afe4404.o`
- `obj-$(CONFIG_MAX30100) += max30100.o`
- `obj-$(CONFIG_MAX30102) += max30102.o`

## Control Flow
There is no runtime control flow. Object inclusion is entirely controlled by the selected Kconfig symbols.

## Dependencies
The file depends on symbol definitions in `drivers/iio/health/Kconfig`; bus, regmap, and buffer dependencies are expressed there rather than in this Makefile.

## Integration Points
It is the build-time composition point for IIO health sensor drivers. For this work item, `CONFIG_AFE4403` is the relevant path and builds `afe4403.o`.

## Risks
Kconfig and Makefile entries must remain alphabetically organized and synchronized. Adding a driver in one file without the other would make it unbuildable or unselectable.

## Test/Build Signals
Build with each health sensor config enabled as module and built-in. For AFE4403, successful compilation confirms SPI regmap and triggered-buffer dependencies were selected by Kconfig.
