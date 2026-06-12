# Research: sources/linux/sound/aoa/core/alsa.h

## Purpose
Declares private AOA ALSA initialization and cleanup helpers.

## Important APIs/Data Structures
`aoa_alsa_init()` and `aoa_alsa_cleanup()` are declared for AOA core use.

## Control Flow
No runtime flow; declarations are implemented in `alsa.c`.

## Dependencies
Includes `../aoa.h` for AOA and ALSA type context.

## Integration Points
`core.c` includes this header to create/destroy the ALSA card around fabric lifetime.

## Risks
Header scope is private to core; exposing only init/cleanup keeps codec modules using public helpers from `aoa.h`.

## Test/Build Signals
Compile signal is successful inclusion by AOA core sources.
