# Research: sources/libbpf/src/zip.h

Source group: `group-004758-d525f6d257c1`
Grouped report: `Docs/researches/groups/group-004758-d525f6d257c1_research.md`

## `sources/libbpf/src/zip.h`
Purpose: declares the opaque ZIP archive handle and the small API for opening archives and retrieving entry metadata/data slices.

- Important symbols: `struct zip_archive`, `struct zip_entry`, `zip_archive_open()`, `zip_archive_close()`, `zip_archive_find_entry()`.
- Key configuration: comments document the supported ZIP subset and the meaning of `compression`, `name`, `data`, and `data_offset`.
- Dependencies: Linux integer types only.
- Integration role: stable front door for the lightweight ZIP reader in `zip.c`.
- Risks: `zip_archive_open()` comment says it returns `NULL` on error, while the implementation in `zip.c` uses `ERR_PTR(...)`; that interface mismatch is notable for callers.
- Study notes: `zip_entry` exposes raw archive-backed pointers, so archive lifetime must outlive any use of returned entry data.
