# Research: sources/linux/drivers/hwtracing/stm/Makefile

## Purpose
This Makefile maps STM Kconfig symbols to build objects and aggregates multi-file STM modules.

## Important APIs/data structures
`stm_core-y` combines `core.o` and `policy.o`. Protocol modules are `stm_p_basic.o` and `stm_p_sys-t.o`. Optional modules include `dummy_stm.o`, `stm_console.o`, `stm_heartbeat.o`, and `stm_ftrace.o`.

## Control flow
There is no runtime flow. Kbuild uses the selected config symbols to compile and link each STM component.

## Dependencies
The file depends on the symbols defined in the adjacent Kconfig. Multi-object variables must match object names produced from the listed C files.

## Integration points
`CONFIG_STM` builds the core framework. Protocol and source objects register with the core at module init.

## Risks
Core functionality spans `core.c` and `policy.c`; omitting either would break registration or configfs policy. Protocol module names are used by the core request path, so object/module naming matters.

## Test/build signals
Expected build outputs are `stm_core`, optional protocol modules, optional dummy device, and optional source modules according to config. Link success validates exported STM symbols across the local modules.
