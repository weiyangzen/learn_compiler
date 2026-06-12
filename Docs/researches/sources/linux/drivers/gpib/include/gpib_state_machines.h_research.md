# Research: sources/linux/drivers/gpib/include/gpib_state_machines.h

## Purpose
This header defines small enums representing IEEE-488 talker and listener state used by controller helper libraries.

## Important APIs/data structures
`enum talker_function_state` includes `talker_idle`, `talker_addressed`, `talker_active`, and `serial_poll_active`. `enum listener_function_state` includes `listener_idle`, `listener_addressed`, and `listener_active`.

## Control flow
No executable flow is present. NEC7210 and TMS9914 helper code updates these enum values from address-status register bits during interrupt and status-update paths.

## Dependencies
The header has no external type dependencies beyond standard C enum support and has an include guard.

## Integration points
`nec7210.h` and `tms9914.h` embed these states in their private controller structs. Board drivers use the resulting status indirectly through gpib_common `TACS` and `LACS` bits.

## Risks
The states are simplified summaries of the IEEE-488 talker/listener functions. Any code requiring more detailed substates must inspect hardware status directly or extend these enums carefully.

## Test/build signals
Compilation of NEC7210/TMS9914 helpers confirms integration. Runtime validation is correct transitions of `TACS`, `LACS`, and serial poll status during addressing and ATN changes.
