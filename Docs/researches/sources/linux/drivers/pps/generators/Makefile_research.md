# Research: sources/linux/drivers/pps/generators/Makefile

## Purpose
This Makefile connects PPS generator Kconfig symbols to the generator core and concrete generator drivers.

## Important APIs/Data Structures
`pps_gen_core-y` consists of `pps_gen.o` and `sysfs.o`. `obj-$(CONFIG_PPS_GENERATOR)` builds the core object, while `obj-$(CONFIG_PPS_GENERATOR_DUMMY)` and `obj-$(CONFIG_PPS_GENERATOR_TIO)` build `pps_gen-dummy.o` and `pps_gen_tio.o`. `ccflags-$(CONFIG_PPS_DEBUG)` adds debug builds.

## Control Flow
Kbuild composes the generator core when the generator subsystem is selected and adds concrete generator drivers according to their individual symbols.

## Dependencies
The file depends on Kbuild and the generator Kconfig symbols. Concrete generators depend on exported symbols from the generator core.

## Integration Points
The core exports `pps_gen_register_source()`, `pps_gen_unregister_source()`, and `pps_gen_event()` for generator drivers built from this directory.

## Risks
Concrete generator modules can be selected separately from the core only through symbols under `PPS_GENERATOR`; Kconfig should keep that relationship intact. Debug flags apply to this directory only.

## Test/Build Signals
Build artifacts should include `pps_gen_core.o` with `pps_gen.o` and `sysfs.o`, plus selected generator driver objects. Compile commands should contain `-DDEBUG` when PPS debug is enabled.
