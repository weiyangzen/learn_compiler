# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/core917d.c

## Purpose
This file defines 917d display core support by combining common 507d mechanics, 907d capability handling, 917d head callbacks, and 907d output/CRC support.

## Important APIs/Data Structures
- `core917d` is the generation-specific `struct nv50_core_func`.
- It selects `head917d`, `dac907d`, `sor907d`, optional `crc907d`, and shared init/update/notifier helpers.
- `core917d_new()` delegates construction to `core507d_new_()`.

## Control Flow
Class dispatch constructs a core channel with the 917d function table. Init and updates use 507d routines; capability initialization uses 907d notifier layout; head programming uses 917d callbacks.

## Dependencies
It depends on `core.h`, `head.h`, and optional debugfs CRC support.

## Integration Points
`nv50_core_new()` selects this for GK104/GK110/GM/GP class display core objects. It feeds the rest of NV50 display initialization with generation-appropriate head methods.

## Risks
Reusing 907d DAC/SOR/CRC behavior assumes no incompatible 917d method differences. Any missing 917d-specific capability handling would be hidden behind the reused 907d caps path.

## Test/Build Signals
Runtime signals include successful construction on supported Kepler/Maxwell/Pascal classes, no capability timeout, working output control, and optional CRC capture through the inherited 907d CRC implementation.
