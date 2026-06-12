# Research: sources/libunwind/src/coredump/ucd_file_table.c

## Purpose
Implements the backing-file table used by the coredump backend to track executable and shared-library images referenced by core segments.

## Important APIs/Data Structures
Provides `ucd_file_init()`, `ucd_file_dispose()`, `ucd_file_map()`, `ucd_file_unmap()`, `ucd_file_table_init()`, `ucd_file_table_dispose()`, `ucd_file_table_insert()`, and `ucd_file_table_at()`. Core data types are `ucd_file_t` and `ucd_file_table_t`.

## Control Flow
Individual file objects lazily open and `mmap` the backing file on first map request. The table starts with capacity two, rejects duplicate filenames by linear search, doubles capacity with `realloc`, and hands back stable integer indices. Disposal walks all entries, unmaps/closes files, and frees the table storage.

## Dependencies
Depends on `ucd_file_table.h` plus standard file, stat, and memory-mapping syscalls.

## Integration Points
This table underpins Linux `NT_FILE` parsing, memory access from backing images, and ELF-image mapping during coredump unwind-table discovery.

## Risks
Insertion uses `realloc` without zeroing new slots, which is fine because only initialized entries are accessed, but it does mean ownership discipline matters. Lookup is linear, so very large mapping sets may be inefficient.

## Test/Build Signals
Runtime signals include duplicate-file deduplication, lazy mmap behavior, correct cleanup of opened files, and successful indexing when multiple segments share one backing object.
