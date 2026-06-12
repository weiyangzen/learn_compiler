# Research: sources/linux/drivers/media/pci/ngene/Makefile

## Purpose
This Makefile defines how the nGene driver module is assembled and which include paths it needs for media frontend and tuner headers.

## Important APIs/Data Structures
- `ngene-objs` links `ngene-core.o`, `ngene-i2c.o`, `ngene-cards.o`, and `ngene-dvb.o` into one module.
- `obj-$(CONFIG_DVB_NGENE) += ngene.o` ties compilation to the Kconfig symbol.
- `ccflags-y` adds DVB frontend and tuner include directories.

## Control Flow
There is no runtime flow. During kernel build, enabled `CONFIG_DVB_NGENE` causes kbuild to compile the listed objects and link them as `ngene.o`.

## Dependencies
The Makefile depends on the Kconfig symbol and on headers under `drivers/media/dvb-frontends/` and `drivers/media/tuners/`, matching direct includes in `ngene-cards.c`.

## Integration Points
The object list mirrors the internal module split: card tables and PCI registration in `ngene-cards.c`, device lifecycle and firmware commands in `ngene-core.c`, DVB data paths in `ngene-dvb.c`, and firmware-mediated I2C in `ngene-i2c.c`.

## Risks
Adding a new nGene source file without updating `ngene-objs` would silently omit its definitions from the module. Removing include flags without converting includes to full paths would break compilation of card-specific frontend/tuner headers.

## Test/Build Signals
Build output should contain a single `ngene.o` module made from four object files. Compile failures for `stv*`, `cxd*`, `tda*`, or tuner headers point to include path or Kconfig dependency drift.
