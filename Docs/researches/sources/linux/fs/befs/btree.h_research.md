# Research: sources/linux/fs/befs/btree.h

## Purpose
This header declares the public BeFS B+tree lookup and sequential-read interfaces used for directories.

## Important APIs/Data Structures
Declared APIs are `befs_btree_find` and `befs_btree_read`. They operate on a `struct super_block`, a BeFS `befs_data_stream`, string keys or numeric key positions, and return `befs_off_t` values plus key metadata.

## Control Flow
There is no control flow in the header. It exposes exact-match key lookup and ordered key iteration implemented in `btree.c`.

## Dependencies
The header depends on BeFS types from `befs.h`/`befs_fs_types.h` being visible to includers and on VFS `struct super_block`.

## Integration Points
`linuxvfs.c` uses `befs_btree_find` for directory lookup and `befs_btree_read` for readdir. `btree.c` implements both on top of datastream reads.

## Risks
The APIs currently model string-key directory trees only. Callers must allocate a large enough key buffer for `befs_btree_read`, and must interpret `BEFS_BT_END`, `BEFS_BT_EMPTY`, and error codes distinctly.

## Test/Build Signals
Build signals are matching prototypes between `btree.c` and users. Runtime signals include directory lookup finding names by B+tree key and readdir stopping cleanly on `BEFS_BT_END`.
