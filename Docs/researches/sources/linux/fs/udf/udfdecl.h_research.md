# Research: sources/linux/fs/udf/udfdecl.h

## Purpose
`udfdecl.h` is the central declaration header for UDF. It includes descriptor headers, logging macros, common constants, inline layout helpers, core iterator/descriptor structures, and cross-file function prototypes.

## Important APIs/Data Structures
- Logging macros `udf_err()`, `udf_warn()`, `udf_info()`, and `udf_debug()` standardize diagnostics.
- Constants such as `UDF_DEFAULT_PREALLOC_BLOCKS`, `UDF_NAME_LEN`, and extent masks are shared across implementation files.
- `udf_file_entry_alloc_offset()` and `udf_ext0_offset()` compute variable offsets inside file entries.
- `struct udf_fileident_iter` is the directory iterator state shared by directory and namei code.
- `struct udf_vds_record` and `struct generic_desc` support volume descriptor sequence processing.
- Function prototypes connect superblock, inode, misc, partition, unicode, ialloc, truncate, balloc, directory, and time modules.

## Control Flow
The header has inline helpers only. `udf_updated_lvid()` marks the LVID dirty and asserts it is open. `udf_dir_entry_len()` computes aligned FID record length. `udf_iget()` and `udf_iget_special()` wrap `__udf_iget()` with hidden-inode policy. `udf_get_lb_pblock()` wraps partition translation for logical block addresses.

## Dependencies
It includes ECMA-167 and OSTA UDF layout headers, Linux filesystem and buffer-head APIs, UDF superblock state, endian helpers, and UDF inode state.

## Integration Points
Every listed UDF C file includes this header directly or indirectly. It is the contract layer that lets `namei.c` call allocation and iterator helpers, `super.c` export metadata inode lookup, `partition.c` call inode mapping, and `truncate.c` update allocation descriptors.

## Risks
Because this file is the shared contract, prototype or inline layout changes have broad blast radius. Offset helpers must match on-disk file entry layouts exactly. `udf_updated_lvid()` assumes a valid open LVID and will `BUG_ON()` otherwise.

## Test/Build Signals
Any UDF build exercises this header. Good integration signals include successful compilation with all UDF objects, clean mount/unmount with LVID updates, and directory iteration/mutation that validates `udf_fileident_iter` consumers.

