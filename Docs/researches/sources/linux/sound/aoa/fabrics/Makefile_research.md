# Research: sources/linux/sound/aoa/fabrics/Makefile

## Purpose
Builds the AOA layout fabric module.

## Important APIs/Data Structures
Defines `snd-aoa-fabric-layout-y += layout.o` and gates it with `CONFIG_SND_AOA_FABRIC_LAYOUT`.

## Control Flow
Kbuild includes `layout.o` only for the layout fabric symbol.

## Dependencies
Depends on `layout.c` and selected soundbus/I2S symbols.

## Integration Points
Entered from `sound/aoa/Makefile`; output module registers a `soundbus_driver` and AOA fabric.

## Risks
Object aggregation is simple; wrong config gating would break device-tree layout based assembly.

## Test/Build Signals
Build output is `snd-aoa-fabric-layout.o` when enabled.
