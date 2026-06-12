# Research: sources/linux/fs/xfs/scrub/attr.h

## Purpose
This header declares shared storage and helper APIs for online scrub and repair of extended attributes. It lets scrub and repair use the same buffers and byte-range map helper.

## Important APIs and Data Structures
- `struct xchk_xattr_buf` stores used/free bitmaps, a salvaged name buffer, a value buffer, and the value buffer size.
- `xchk_xattr_set_map` marks a byte range in a map and reports conflicts.
- `xchk_setup_xattr_buf` allocates or resizes the common xattr scratch buffer.

## Control Flow
Callers request a buffer size with `xchk_setup_xattr_buf`, use the `usedmap` and `freemap` to track bytes inside attr blocks or shortform forks, and use `name`/`value` scratch buffers while validating or rebuilding attrs. Cleanup is registered in `attr.c`.

## Dependencies
The header depends on scrub context definitions and the XFS attr geometry supplied through `sc->mp->m_attr_geo`.

## Integration Points
`attr.c` owns allocation and structural validation. `attr_repair.c` reuses the same maps and buffers while salvaging names and values into temporary files.

## Risks
The structure holds raw pointers with lifecycle controlled by the scrub context cleanup callback; users must not retain them after scrub teardown. `value_sz` must be checked before loading remote attr values.

## Test and Build Signals
Compile coverage ensures the shared declarations match scrub and repair users. Runtime signals come from xattr scrub and repair paths that allocate, resize, and reuse these buffers.
