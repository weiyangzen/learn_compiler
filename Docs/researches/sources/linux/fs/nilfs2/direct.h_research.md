# Research: sources/linux/fs/nilfs2/direct.h

## Purpose
`direct.h` defines the public interface and capacity constants for NILFS direct block mapping.

## Important APIs/data structures
- `NILFS_DIRECT_NBLOCKS` computes inline direct pointer count from `NILFS_BMAP_SIZE`.
- `NILFS_DIRECT_KEY_MIN` and `_MAX` define valid direct logical block keys.
- `nilfs_direct_init()` installs direct bmap operations.
- `nilfs_direct_delete_and_convert()` rebuilds direct state from gathered mapping arrays after deleting one key.

## Control flow
The header exposes only initialization and conversion because normal lookup/insert/delete flow is reached through `struct nilfs_bmap_operations` after initialization.

## Dependencies
It includes Linux type and buffer-head definitions plus local `bmap.h` for the shared bmap structure.

## Integration points
`direct.c` implements the declarations. Bmap initialization code selects direct mapping for small files, and B-tree code interacts with conversion paths.

## Risks
The direct capacity formula depends on the bmap on-disk inline data size and reserves space for the direct-node header. Callers must not use direct APIs for keys above `NILFS_DIRECT_KEY_MAX`.

## Test/build signals
Compile checks should catch bmap structure drift. Runtime coverage should exercise maximum direct key boundaries and conversion thresholds.
