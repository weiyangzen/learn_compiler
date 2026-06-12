# Research: sources/linux/sound/soc/sof/sof-of-dev.h

## Purpose
This header declares the generic OF/Device Tree SOF platform wrapper interface.

## Important APIs/Data Structures
`struct snd_sof_of_mach` stores a machine-driver descriptor and an optional SOF descriptor pointer. The header declares `sof_of_pm`, `sof_of_probe`, `sof_of_remove`, and `sof_of_shutdown`.

## Control Flow
There is no executable logic here. Platform drivers include the header, expose matching OF tables, and call or assign the declared functions in their platform-driver callbacks.

## Dependencies
It depends on platform-device types, device PM ops, and `struct snd_sof_pdata` from SOF platform data.

## Integration Points
It is the bridge contract between per-SoC OF match drivers and the common SOF OF wrapper implementation in `sof-of-dev.c`.

## Risks
The wrapper requires match data to resolve to a valid `struct sof_dev_desc`; a platform driver that omits match data will fail at probe time.

## Test/Build Signals
Compile coverage is provided when OF-based SOF platform drivers include this header. Runtime validation comes from an OF platform driver binding and sharing `sof_of_pm`.
