# Research: sources/linux/fs/udf/udf_i.h

## Purpose
`udf_i.h` defines UDF per-inode private state and small helpers used by all inode, directory, allocation, symlink, and truncate code.

## Important APIs/Data Structures
- `struct extent_position` identifies a descriptor cursor by buffer head, offset, and logical block address.
- `struct udf_ext_cache` caches an extent position and logical byte start.
- `struct udf_inode_info` embeds `struct inode` and stores UDF-specific location, unique ID, extended attribute length, allocation descriptor length, total extent length, allocation goals, flags, inline data, stream state, metadata buffer tracking, extent cache, and synchronization primitives.
- `UDF_I()` converts a VFS inode to UDF private inode state.

## Control Flow
This header has no standalone control flow. Its locking comment defines the expected synchronization contract: `i_data_sem` and inode mutex protect regular-file/symlink allocation state; directory state is protected by inode mutex; extent changes require write-side `i_data_sem`.

## Dependencies
It depends on kernel inode, buffer-head, rw-semaphore, spinlock, mapping metadata, and UDF logical address types included by users.

## Integration Points
`super.c` allocates and initializes `udf_inode_info`. `namei.c`, `partition.c`, `symlink.c`, `truncate.c`, and `misc.c` all use `UDF_I()` to access inline data, allocation type, physical inode location, and extent lengths. The wider UDF inode implementation owns most extent helper behavior.

## Risks
The structure mixes persistent on-disk-derived values with in-memory caches and locks. Incorrect lock ordering around `i_data_sem`, inode mutex, and extent cache spinlock can race allocation or truncation. `i_data` points to variable-layout file-entry data, so callers must respect `i_lenEAttr`, `i_lenAlloc`, and allocation type.

## Test/Build Signals
Compile-time use of `container_of()` and embedded inode layout is the primary build signal. Runtime testing should stress concurrent writes, truncation, symlink reads, directory mutation, and metadata buffer dirtying to validate the locking contract.

