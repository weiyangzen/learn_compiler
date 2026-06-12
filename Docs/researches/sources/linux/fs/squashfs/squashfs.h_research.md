# Research: sources/linux/fs/squashfs/squashfs.h

## Purpose
Acts as the internal SquashFS interface header. It declares cross-file functions, operation tables, trace/error macros, and the decompressor-thread abstraction used across the filesystem implementation.

## Important APIs/Data Structures
- Logging macros `TRACE`, `ERROR`, and `WARNING` standardize messages.
- `SQUASHFS_READ_PAGES` derives the data cache size from file-cache configuration.
- Declares block, cache, decompressor, export, fragment, file, id, inode, and xattr helpers.
- `struct squashfs_decompressor_thread_ops` defines create/destroy/decompress/max callbacks for threading models.
- Declares VFS operation tables such as `squashfs_aops`, `squashfs_file_operations`, `squashfs_dir_ops`, and xattr handlers.

## Control Flow
The header has little executable flow, but it fixes how modules call each other. `super.c` initializes objects declared here, and runtime read paths follow these declared helper boundaries.

## Dependencies
Depends on kernel VFS types included by users and on Kconfig symbols for conditional declarations. It assumes `struct squashfs_sb_info`, `struct squashfs_page_actor`, and other types are visible in implementation files.

## Integration Points
All listed SquashFS C files include this header or compatible companion headers. It is the primary coupling point between mount setup, metadata parsing, block I/O, file operations, and decompression.

## Risks
Prototype drift here causes build failures or subtle ABI mismatches across translation units. Conditional declarations must stay synchronized with Kconfig and Makefile choices.

## Test/Build Signals
A full matrix build of SquashFS options is the main signal for this header. Link failures around operation tables or thread ops point to declaration/definition mismatches.
