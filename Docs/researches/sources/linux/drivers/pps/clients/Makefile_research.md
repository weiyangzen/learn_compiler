# Research: sources/linux/drivers/pps/clients/Makefile

## Purpose
This Makefile maps PPS client Kconfig symbols to client object files.

## Important APIs/Data Structures
Object rules are `pps-ktimer.o`, `pps-ldisc.o`, `pps_parport.o`, and `pps-gpio.o`. `ccflags-$(CONFIG_PPS_DEBUG)` injects `-DDEBUG`.

## Control Flow
Kbuild includes each object only when its matching `CONFIG_PPS_CLIENT_*` symbol is enabled. Debug instrumentation is controlled globally by top-level PPS debug configuration.

## Dependencies
The file depends on the symbols declared in `clients/Kconfig` and on Kbuild handling per-object module names.

## Integration Points
It connects the top-level PPS build traversal to concrete client implementations.

## Risks
A mismatch between Kconfig symbol names and Makefile object rules would silently omit a selected client. The underscore in `pps_parport.o` differs from the dash naming style of other clients and should be preserved.

## Test/Build Signals
Expected signals are generated modules named `pps-ktimer`, `pps-ldisc`, `pps_parport`, and `pps-gpio` when configured as modules.
