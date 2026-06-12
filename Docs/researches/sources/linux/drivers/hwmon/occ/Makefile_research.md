# Research: sources/linux/drivers/hwmon/occ/Makefile

## Purpose
This Makefile maps the OCC Kconfig symbols to module/object composition for the shared OCC hwmon core and the POWER8/POWER9 transport drivers.

## Important APIs/data structures
- `occ-hwmon-common-objs := common.o sysfs.o` builds the shared exported OCC support from common sensor parsing and extra sysfs status code.
- `occ-p8-hwmon-objs := p8_i2c.o` builds the POWER8 I2C transport module.
- `occ-p9-hwmon-objs := p9_sbe.o` builds the POWER9/P10 SBE transport module.
- `obj-$(CONFIG_SENSORS_OCC)` and transport-specific `obj-*` lines include objects according to Kconfig selection.

## Control flow
There is no runtime control flow. Kbuild expands the object lists when the corresponding configuration symbol is built-in or modular, producing the common object and whichever transport object is enabled.

## Dependencies
The Makefile depends on Kconfig symbols from the same directory. The common module must be available to satisfy exported functions used by `p8_i2c.o` and `p9_sbe.o`.

## Integration points
It integrates `common.c` and `sysfs.c` into one shared module and leaves transport-specific bus probing in separate modules. This mirrors `Kconfig`, where transport selections choose the common support.

## Risks
Changing object names can break documented module names or modprobe expectations. Omitting `sysfs.o` from the common object would remove exported OCC status attributes. Building a transport without common support would cause unresolved `occ_setup()`/`occ_shutdown()` and related symbols.

## Test/build signals
Build signals include correct creation of `occ-hwmon-common.o`, `occ-p8-hwmon.o`, and `occ-p9-hwmon.o` for the selected symbols, successful module linking, and transport modules resolving common OCC exported symbols.
