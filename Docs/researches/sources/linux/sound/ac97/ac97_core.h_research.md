# Research: sources/linux/sound/ac97/ac97_core.h

## Purpose
Provides a small shared helper for matching AC97 vendor IDs against masks.

## Important APIs/Data Structures
`ac97_ids_match(id1, id2, mask)` returns whether the masked IDs compare equal.

## Control Flow
The inline helper applies the mask to both IDs and compares the results.

## Dependencies
Depends only on basic kernel C types and is included by the new AC97 bus implementation.

## Integration Points
`bus.c` uses it in `ac97_bus_match()` to match `ac97_id` driver tables against probed codec vendor IDs.

## Risks
Mask semantics are central to driver binding; callers must pass masks that preserve the intended vendor/device bits.

## Test/Build Signals
Compile signal is inclusion by `sound/ac97/bus.c`; functional signal is correct codec-driver matching.
