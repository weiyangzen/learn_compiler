# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/core/option.c

## Purpose
Parses Nouveau/NVKM comma-separated option strings for string, boolean, long, and debug-level values.

## Important APIs/data structures
Exports `nvkm_stropt()`, `nvkm_boolopt()`, `nvkm_longopt()`, and `nvkm_dbgopt()`. Uses plain option strings with `key=value` and comma separators.

## Control flow
`nvkm_stropt()` scans for a matching key and returns the value substring length. Boolean and long helpers interpret that substring with defaults on missing/invalid values. Debug parsing supports scoped `SUB=level` style and maps names such as fatal/error/debug/spam to NV debug constants.

## Dependencies
Depends on string helpers, `kstrtol()`, temporary kernel allocation, and debug config constants.

## Integration points
Used by clients, subdevices, and engines to decide enablement and debug verbosity.

## Risks
Parsing is permissive; invalid boolean values leave defaults. Debug scoping state can be confusing in compound option strings. Returned string pointers are not NUL-terminated, so callers must use `arglen`.

## Test/build signals
Unit-style tests should cover missing keys, empty values, scoped debug options, invalid longs, and case-insensitive booleans.
