# Research: sources/libbpf/src/zip.c

Source group: `group-004758-d525f6d257c1`
Grouped report: `Docs/researches/groups/group-004758-d525f6d257c1_research.md`

## `sources/libbpf/src/zip.c`
Purpose: implements minimal read-only ZIP archive parsing sufficient to locate entries and expose raw compressed/uncompressed payload bytes without decompression.

- Important symbols: packed structs `end_of_cd_record`, `cd_file_header`, `local_file_header`; `struct zip_archive`; functions `zip_archive_open()`, `zip_archive_close()`, `zip_archive_find_entry()`.
- Key logic/configuration: mmaps the whole archive, scans backward near EOF to find the end-of-central-directory record, rejects unsupported archive modes, walks central-directory headers by count, and resolves an entry back to its local file header and data offset.
- Dependencies: POSIX file APIs, `mmap`, integer types, and libbpf internal error-pointer conventions.
- Integration role: provides binary-tooling support for consuming ZIP-packaged artifacts from within libbpf without external unzip dependencies.
- Risks: explicitly rejects ZIP64, multipart archives, encryption, and streaming/data-descriptor entries; relies on packed, potentially unaligned structure reads; no decompression is performed, so callers must interpret `compression` correctly.
- Study notes: `check_access()` is the critical safety gate for all offset arithmetic; `find_cd()` and `get_entry_at_offset()` together define the supported ZIP subset.
