# Research: sources/linux/drivers/iio/dac/Makefile

## Purpose
Maps IIO DAC Kconfig symbols to DAC driver object files.

## Important APIs/Data Structures
- The relevant mappings include `ad3530r.o`, `ad3552r-hs.o`, `ad3552r-common.o`, `ad3552r.o`, `ad5064.o`, `ad5360.o`, `ad5380.o`, `ad5421.o`, `ad5446.o`, `ad5446-spi.o`, `ad5446-i2c.o`, and `ad5449.o`.
- Ordering is mostly alphabetical, with the AD5064 line appearing after AD5624R in this snapshot.

## Control Flow
There is no runtime flow. Kbuild includes objects according to `obj-$(CONFIG_...)` expansion.

## Dependencies
Depends on the symbols defined in the DAC Kconfig file and on each source file exporting/importing any needed module namespaces.

## Integration Points
This file connects user-selected DAC driver options to actual compilation and module output. Common-library objects such as `ad3552r-common.o` and `ad5446.o` are built through helper symbols selected by bus-facing drivers.

## Risks
If a frontend driver imports a namespace from a common object but the helper symbol is not selected, linkage fails. Object names must match module names documented in Kconfig help text.

## Test/Build Signals
Build signals are successful object inclusion under the relevant config symbols and no unresolved exports for shared AD3552R or AD5446 helpers.
