# Research: sources/linux/drivers/hwmon/peci/Makefile

## Purpose
This Makefile maps PECI hwmon Kconfig symbols to the CPU and DIMM temperature client module objects.

## Important APIs/Data Structures
- `peci-cputemp-y := cputemp.o` builds the CPU temperature client from `cputemp.c`.
- `peci-dimmtemp-y := dimmtemp.o` builds the DIMM temperature client from `dimmtemp.c`.
- `obj-$(CONFIG_SENSORS_PECI_CPUTEMP)` and `obj-$(CONFIG_SENSORS_PECI_DIMMTEMP)` control inclusion of those composite objects.

## Control Flow
There is no runtime control flow. During the kernel build, Kbuild includes `peci-cputemp.o` and/or `peci-dimmtemp.o` according to the matching Kconfig symbols.

## Dependencies
- Driven by the PECI hwmon Kconfig symbols in the same directory.
- The source files depend on PECI CPU helper exports, but this Makefile only composes the objects.

## Integration Points
- Connects the visible Kconfig options to module names documented in help text.
- Provides a stable place to add future PECI hwmon object composition if the clients are split into multiple source files.

## Risks
- The hidden `SENSORS_PECI` symbol does not build anything here; introducing common implementation files would require additional Makefile entries.
- Object names must stay aligned with module names expected by Kconfig help and module aliases.

## Test/Build Signals
- Build checks should verify that `CONFIG_SENSORS_PECI_CPUTEMP=m` produces `peci-cputemp.ko` and `CONFIG_SENSORS_PECI_DIMMTEMP=m` produces `peci-dimmtemp.ko`.
- Built-in configurations should compile `cputemp.o` and `dimmtemp.o` into the hwmon PECI directory as selected.
