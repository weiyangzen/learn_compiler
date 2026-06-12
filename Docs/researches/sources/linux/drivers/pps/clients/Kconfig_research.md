# Research: sources/linux/drivers/pps/clients/Kconfig

## Purpose
This file declares configurable PPS event-source clients. These clients turn hardware or synthetic events into PPS core events through `pps_register_source()` and `pps_event()`.

## Important APIs/Data Structures
Symbols are `PPS_CLIENT_KTIMER`, `PPS_CLIENT_LDISC`, `PPS_CLIENT_PARPORT`, and `PPS_CLIENT_GPIO`. The TTY line discipline depends on `TTY`; the parport client depends on `PARPORT`.

## Control Flow
Once top-level `PPS` is enabled, this file presents a client-support comment and individual tristate choices. Each choice drives one module/object in `clients/Makefile`.

## Dependencies
The file depends on top-level PPS configuration and the relevant subsystem dependencies for TTY and parallel port support.

## Integration Points
Selections here map directly to `pps-ktimer.o`, `pps-ldisc.o`, `pps_parport.o`, and `pps-gpio.o`. These modules integrate with LinuxPPS by registering PPS sources.

## Risks
The GPIO client has no Kconfig dependency on a specific firmware interface, so useful runtime setup requires platform/DT data outside this file. The timer client is debug-only and should not be mistaken for a real precision source.

## Test/Build Signals
Build signals are the corresponding `CONFIG_PPS_CLIENT_*` symbols and emitted modules when selected as `m`.
