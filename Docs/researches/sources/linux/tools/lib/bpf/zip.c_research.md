# Research: sources/linux/tools/lib/bpf/zip.c

## Purpose
Implements a small read-only ZIP archive reader for libbpf use cases that need to locate entries without a full ZIP dependency.

## Important APIs/Data Structures
Defines packed representations of end-of-central-directory, central-directory file headers, and local file headers. `struct zip_archive` stores mmap data, archive size, central-directory offset, and record count. Public functions are `zip_archive_open`, `zip_archive_close`, and `zip_archive_find_entry`; output is `struct zip_entry`.

## Control Flow
`zip_archive_open` opens the file, bounds size to 32 bits, mmaps it, and calls `find_cd`. `find_cd` scans backward up to the maximum EOCD comment range and `try_parse_end_of_cd` validates single-disk, non-ZIP64 central-directory metadata. `zip_archive_find_entry` walks central-directory records, compares names, rejects encrypted or data-descriptor entries, and resolves the matching local header through `get_entry_at_offset`.

## Dependencies
Uses `open`, `lseek`, `mmap`, packed GCC attributes, Linux integer types, `ERR_PTR`, and libc string/memory helpers.

## Integration Points
Provides archive entry discovery for libbpf code that can consume mapped compressed or uncompressed entry bytes elsewhere.

## Risks
Only basic ZIP files are supported; ZIP64, multi-disk archives, encryption, and streaming/data descriptors are rejected. `zip_entry.data_length` is compressed size, so callers must handle compression methods correctly. Access checking must guard integer overflow and malformed offsets.

## Test/Build Signals
Tests should include empty/truncated files, comments, unsupported ZIP64/multi-disk flags, encrypted/data-descriptor entries, duplicate names, malformed central directory offsets, and valid stored/deflated entries.
