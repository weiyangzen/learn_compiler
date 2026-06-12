# Research: sources/linux/sound/ac97/Kconfig

## Purpose
Defines the newer AC97 bus configuration symbols.

## Important APIs/Data Structures
`AC97_BUS_NEW` is a tristate for the modern AC97 bus, and `AC97_BUS_COMPAT` enables compatibility with legacy `snd_ac97` users when the old bus is not selected.

## Control Flow
Ported drivers select `AC97_BUS_NEW`; compatibility code is available only when the new bus is enabled and the legacy `AC97_BUS` symbol is absent.

## Dependencies
`AC97_BUS_COMPAT` depends on `AC97_BUS_NEW` and `!AC97_BUS`.

## Integration Points
Feeds `sound/ac97/Makefile`, which builds `bus.o`, `codec.o`, and optionally `snd_ac97_compat.o`.

## Risks
Selecting both old and new AC97 bus paths is intentionally prevented for compat, reducing duplicate symbol risk. Drivers must select the correct bus generation.

## Test/Build Signals
Config/build signals are `CONFIG_AC97_BUS_NEW` and optional `CONFIG_AC97_BUS_COMPAT` producing `sound/ac97/ac97.o`.
