# Research: sources/linux/fs/pstore/Kconfig

## Purpose
This Kconfig file defines the persistent storage feature set: the core pstore filesystem, optional compression, console/pmsg/ftrace frontends, RAM-backed `ramoops`, the zoned storage layer, and block-device backed pstore.

## Important APIs/Data Structures
The meaningful configuration symbols are `PSTORE`, `PSTORE_DEFAULT_KMSG_BYTES`, `PSTORE_COMPRESS`, `PSTORE_CONSOLE`, `PSTORE_PMSG`, `PSTORE_FTRACE`, `PSTORE_RAM`, `PSTORE_ZONE`, `PSTORE_BLK`, `PSTORE_BLK_BLKDEV`, and the pstore/blk sizing and reason symbols. These symbols control which objects the adjacent Makefile builds and which compile-time defaults the C files use.

## Control Flow
Configuration starts with `PSTORE`; all frontends and backends depend on it. `PSTORE_COMPRESS` selects zlib inflate/deflate. `PSTORE_RAM` selects Reed-Solomon ECC helpers. `PSTORE_BLK` depends on block support and selects `PSTORE_ZONE`. The block backend has string and integer defaults for the target block device, kmsg size, max dump reason, and optional pmsg/console/ftrace zone sizes.

## Dependencies
Dependencies encoded here include `BLOCK`, `HAS_IOMEM`, `FUNCTION_TRACER`, `DEBUG_FS`, `RT_MUTEXES`, `ZLIB_INFLATE`, `ZLIB_DEFLATE`, and Reed-Solomon encoder/decoder support.

## Integration Points
The Kconfig symbols integrate directly with `platform.c`, `inode.c`, `ftrace.c`, `pmsg.c`, `ram.c`, `zone.c`, and `blk.c` through `#ifdef` paths, `IS_ENABLED()` checks, module parameter defaults, and object selection.

## Risks
The main risk is invalid or surprising configuration combinations: enabling pstore without a backend, enabling pstore/blk with zero record sizes, or selecting frontend-specific block sizes without the matching frontend. The file also documents that module parameters override Kconfig defaults for pstore/blk.

## Test/Build Signals
Build matrix signals include successful builds with core-only pstore, pstore plus compression disabled/enabled, each frontend individually, `ramoops`, and `pstore_blk`. Configuration UI should hide dependent sizes unless their backend/frontend dependencies are satisfied.
