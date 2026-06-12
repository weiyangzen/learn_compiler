# Research: sources/linux/drivers/media/pci/pluto2/Makefile

## Purpose
This Makefile builds the Pluto2 driver and supplies the include path needed for DVB frontend headers.

## Important APIs/Data Structures
- `obj-$(CONFIG_DVB_PLUTO2) += pluto2.o` links the single driver source when enabled.
- `ccflags-y` adds `drivers/media/dvb-frontends/` to the include search path.

## Control Flow
There is no runtime flow. Kbuild compiles `pluto2.c` into `pluto2.o` when `CONFIG_DVB_PLUTO2` is enabled.

## Dependencies
The include path supports the direct `tda1004x.h` include in `pluto2.c`. The object rule depends on the Kconfig symbol from the same directory.

## Integration Points
The Makefile is the build bridge between `DVB_PLUTO2` and the single-source PCI driver implemented in `pluto2.c`.

## Risks
If the frontend include path changes, `pluto2.c` will stop compiling. Adding more Pluto2 sources later would require changing this Makefile from a single-object rule to a composite object list.

## Test/Build Signals
A successful module build should produce `pluto2.o` under `CONFIG_DVB_PLUTO2`. Header lookup failures for `tda1004x.h` identify Makefile include path issues.
