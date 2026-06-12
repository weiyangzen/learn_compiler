# Research: sources/linux/arch/powerpc/platforms/pseries/of_helpers.h

## Purpose
Declares the public pSeries OF helper used to derive a parent node from a full OF path.

## Important APIs/data structures
- Prototype: `struct device_node *pseries_of_derive_parent(const char *path);`

## Control flow
- This header has no runtime control flow; it exists to expose the helper declaration to other pSeries compilation units.

## Dependencies
- Includes `<linux/of.h>` for `struct device_node`.

## Integration points
- Consumed by code that needs to add or manipulate OF nodes by full path and must first resolve the parent.

## Risks
- Minimal header-only surface; the main risk is interface drift if callers assume behavior not documented in the implementation.

## Test/build signals
- Build signal is successful inclusion and linkage against `of_helpers.c`.
