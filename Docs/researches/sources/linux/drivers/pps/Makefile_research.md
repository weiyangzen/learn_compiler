# Research: sources/linux/drivers/pps/Makefile

## Purpose
This Makefile builds the LinuxPPS core and descends into client/generator directories based on Kconfig symbols.

## Important APIs/Data Structures
`pps_core-y` is composed of `pps.o`, `kapi.o`, and `sysfs.o`; `pps_core-$(CONFIG_NTP_PPS)` adds `kc.o`. `obj-$(CONFIG_PPS)` builds `pps_core.o`, while `obj-y += clients/` and `obj-$(CONFIG_PPS_GENERATOR) += generators/` control subdirectory traversal.

## Control Flow
Kbuild always visits the clients directory so individual client object rules can react to their symbols. Generator directory traversal only occurs when `CONFIG_PPS_GENERATOR` is enabled. Debug builds add `-DDEBUG` through `ccflags-$(CONFIG_PPS_DEBUG)`.

## Dependencies
The file depends on the Kbuild object aggregation model and the configuration symbols declared in PPS Kconfig files.

## Integration Points
It wires `kc.c` into the core only when kernel NTP PPS support is configured, keeping stubs from `kc.h` active otherwise. It also connects source and generator modules to the broader PPS build.

## Risks
Because clients are always traversed, their Makefile and Kconfig dependencies must prevent invalid objects from being compiled. Missing `kc.o` when `NTP_PPS=y` would break kernel-consumer ioctls.

## Test/Build Signals
Build signals include `pps_core.o` containing the expected object list and debug builds compiling with `DEBUG` defined.
