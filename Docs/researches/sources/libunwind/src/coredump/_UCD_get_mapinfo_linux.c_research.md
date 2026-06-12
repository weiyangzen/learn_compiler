# Research: sources/libunwind/src/coredump/_UCD_get_mapinfo_linux.c

## Purpose
Extracts Linux-style file-mapping metadata from `NT_FILE` notes and associates `PT_LOAD` segments in the core with original backing filenames.

## Important APIs/Data Structures
Defines `core_nt_file_hdr_t` and `core_nt_file_entry_t` for the Linux note layout. The main exported function is `_UCD_get_mapinfo()`, with internal visitors `_handle_nt_file_note()` and `_handle_pt_note_segment()`.

## Control Flow
`_UCD_get_mapinfo()` scans `PT_NOTE` program headers, reads each note segment, and visits notes through `_UCD_elf_visit_notes()`. When it finds a `CORE`/`NT_FILE` note, it walks the map entries and corresponding filename string table, matches each range to a `PT_LOAD` segment, and stores the resulting backing-file index in `ui->phdrs[p].p_backing_file_index`. Entries ending with `(deleted)` are intentionally ignored.

## Dependencies
Depends on `_UCD_internal.h`, the core-note helpers, ELF `PT_NOTE` constants, and the backing-file table insertion API.

## Integration Points
This enriches `UCD_info` so `_UCD_access_mem()`, `_UCD_get_elf_image()`, and `_UCD_find_proc_info()` can prefer original ELF files over truncated core segments.

## Risks
The parser trusts the note layout and string ordering and does limited bounds checking. Matching is range-based, so ambiguous overlaps or nonstandard mappings may attach the wrong file.

## Test/Build Signals
Useful tests include Linux core files with executable, shared-library, deleted-file, and non-file-backed mappings, verifying that only valid filenames become backing-file entries.
