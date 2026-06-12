# Research: sources/gcc/libstdc++-v3/config/os/hpux/ctype_base.h

## Purpose
Defines the HP-UX-specific `ctype_base` mask mapping from HP-UX `_IS*` constants.

## Important APIs/Data Structures
- `mask` is `unsigned int`, with the usual narrow-character categories mapped to HP-UX libc bits.

## Control Flow
- Compile-time only.

## Dependencies
- Depends on HP-UX ctype macros.

## Integration Points
- Supplies the mask ABI used together with `__SB_masks` in the configure file.

## Risks
- If the libc mask layout changes, classification silently drifts.

## Test/Build Signals
- Narrow character-class tests provide the main behavioral signal.
