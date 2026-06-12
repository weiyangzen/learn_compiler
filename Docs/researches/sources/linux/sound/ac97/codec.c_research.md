# Research: sources/linux/sound/ac97/codec.c

## Purpose
Acts as the source anchor for AC97 codec public headers in the newer AC97 aggregate object.

## Important APIs/Data Structures
This file currently defines no functions or data; it includes legacy and new AC97 codec/controller headers and SoC header context.

## Control Flow
No runtime control flow exists in this source.

## Dependencies
Depends on AC97 and ALSA SoC header declarations.

## Integration Points
Compiled into `ac97.o` alongside `bus.o`, preserving a place for codec-side helpers while the bus implementation carries current behavior.

## Risks
Because it is intentionally empty, future additions must avoid duplicate symbols with the legacy bus and compatibility layer.

## Test/Build Signals
Build signal is that `codec.o` compiles as part of `CONFIG_AC97_BUS_NEW`.
