# Research: sources/linux/sound/firewire/cmp.h

## Purpose
This header declares the public CMP helper API and `struct cmp_connection` state used by FireWire audio drivers.

## Important APIs/Data Structures
`enum cmp_direction` distinguishes target iPCR and oPCR connections. `struct cmp_connection` stores actual speed, connection state, mutex, ISO resources, last PCR value, plug index, max speed, and direction. Public functions cover init, check-used, reserve, release, establish, break, and destroy.

## Control Flow
Callers initialize a connection for a unit/direction/plug, reserve bandwidth for a maximum payload, establish the PCR connection, stream packets, break the connection, release resources, and destroy the object.

## Dependencies
The header depends on mutex and type definitions plus `iso-resources.h`. The implementation supplies FireWire transaction behavior.

## Integration Points
BeBoB embeds one output and one input `cmp_connection` in `struct snd_bebob`. The abstraction allows stream code to avoid PCR bit manipulation details.

## Risks
Call order matters: destroying while connected triggers warnings, and reserving twice returns busy. Callers must stop packet transmission before breaking a connection.

## Test/Build Signals
Compile-time signals are successful inclusion by CMP users. Runtime signals include correct used-state detection and consistent resource cleanup across start/stop cycles.
