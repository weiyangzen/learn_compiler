# Research: sources/linux/sound/ac97_bus.c

## Purpose
Implements the legacy AC97 driver-model bus and reset helper.

## Important APIs/Data Structures
Exports `snd_ac97_reset()` and `ac97_bus_type`. Internal helper `snd_ac97_check_id()` reads vendor ID registers and validates optional masks.

## Control Flow
Reset optionally tries warm reset and ID check, otherwise performs cold reset then warm reset and validates the vendor ID. Bus init registers a minimal `ac97` bus type at subsystem init and unregisters it on module exit.

## Dependencies
Depends on legacy ALSA AC97 bus ops and Linux driver core/module infrastructure.

## Integration Points
Built from top-level `sound/Makefile` under `CONFIG_AC97_BUS`, independent of full sound enablement so non-sound drivers can share the bus.

## Risks
This path coexists conceptually with the newer AC97 bus but should not be mixed with `AC97_BUS_COMPAT`. Vendor ID values `0` and `0xffffffff` are treated as invalid.

## Test/Build Signals
Build signal is `CONFIG_AC97_BUS`. Runtime signal is `ac97` bus registration and correct reset return values across warm/cold paths.
