# Research: sources/linux/drivers/media/i2c/Makefile

## Purpose
Maps media I2C Kconfig symbols to object files. For the listed sources, it controls building AD5820, ADP1653, ADV7170, and ADV7175 drivers.

## Important APIs/Data Structures
- `obj-$(CONFIG_VIDEO_AD5820) += ad5820.o`
- `obj-$(CONFIG_VIDEO_ADP1653) += adp1653.o`
- `obj-$(CONFIG_VIDEO_ADV7170) += adv7170.o`
- `obj-$(CONFIG_VIDEO_ADV7175) += adv7175.o`

## Control Flow
Kbuild includes each object when the corresponding Kconfig symbol is enabled. The file is otherwise declarative and does not define runtime behavior.

## Dependencies
Depends on Kconfig symbols from the adjacent `Kconfig` and on each driver satisfying its own include/link dependencies.

## Integration Points
This is the build bridge from media I2C configuration to driver compilation. The four listed object lines correspond directly to the four listed I2C source files.

## Risks
The Makefile is long and order-sensitive only in limited cases, but accidental symbol/object mismatches can silently omit a driver or build the wrong object for a selected option.

## Test/Build Signals
Configure each relevant symbol as module and verify the expected `.o` participates in the build and produces the expected module where applicable.
