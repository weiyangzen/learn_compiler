# Research: sources/linux/drivers/media/pci/pt1/Makefile

## Purpose
This Makefile defines the Earthsoft PT1 module composition and include paths.

## Important APIs/Data Structures
- `earth-pt1-objs := pt1.o` creates a composite module from the single PT1 source.
- `obj-$(CONFIG_DVB_PT1) += earth-pt1.o` ties compilation to Kconfig.
- `ccflags-y` adds DVB frontend and tuner include paths.

## Control Flow
There is no runtime flow. Kbuild compiles `pt1.c` into the `earth-pt1` module when enabled.

## Dependencies
The include paths support direct includes for `tc90522.h`, `qm1d1b0004.h`, and `dvb-pll.h` in `pt1.c`.

## Integration Points
The module name from this Makefile matches the `DRIVER_NAME` used inside `pt1.c`, helping produce consistent logs and module artifacts.

## Risks
Adding split PT1 helper files without extending `earth-pt1-objs` would omit code. Include path changes in media frontend/tuner directories would break the current direct include style.

## Test/Build Signals
Successful build produces an `earth-pt1` module from `pt1.o`. Header lookup failures for TC90522, QM1D1B0004, or DVB PLL indicate Makefile or dependency drift.
