# Research: sources/gcc/libiberty/simple-object-xcoff.c

## Purpose
This file implements the `simple-object` backend for AIX XCOFF, covering both 32-bit and 64-bit big-endian formats. It can identify XCOFF objects, enumerate normal sections, expose a synthetic `.go_export` logical section from csect metadata, snapshot basic attributes, and write a minimal output object.

## Important APIs and Data Structures
On-disk structures:
- `external_filehdr`
- `external_scnhdr`
- `external_syment`
- `external_auxent`

Backend-private state:
- `struct simple_object_xcoff_read`: magic, section count, symbol-table offset/count, flags, and section-header offset.
- `struct simple_object_xcoff_attributes`: magic and flags for writing/merging.

Important backend functions:
- `simple_object_xcoff_match`
- `simple_object_xcoff_find_sections`
- `simple_object_xcoff_fetch_attributes`
- `simple_object_xcoff_attributes_merge`
- `simple_object_xcoff_start_write`
- `simple_object_xcoff_write_to_file`

Support helpers:
- `simple_object_xcoff_read_strtab`
- `simple_object_xcoff_write_filehdr`
- `simple_object_xcoff_write_scnhdr`

## Control Flow
Match path:
- Read the big-endian file magic and accept only `U802TOCMAGIC` or `U64_TOCMAGIC`.
- Read the full header and derive symbol-table offsets/counts and section-header offset differently for 32-bit and 64-bit layouts.

Section enumeration:
- Read all section headers and decode their names, falling back to the string table for `/<decimal>` long-name references.
- Callback once per section with file offset and size.
- Then perform special symbol-table scanning for a `.go_export` symbol:
  - read the symbol table
  - locate an external/hidden external symbol named `.go_export`
  - parse its csect auxiliary entry
  - map the symbol's value plus csect length back into the containing section
  - callback an additional logical section named `.go_export`

Write path:
- Stream section data with alignment padding.
- Emit one section header per output section.
- Create a simple symbol table with one file symbol and one static section symbol per section.
- Emit the string table and finally the file header.

## Dependencies
- Includes `config.h`, `libiberty.h`, `simple-object.h`, and `simple-object-common.h`.
- Assumes big-endian decoding exclusively through shared helpers.
- Uses standard allocation/string functions and `errno`.

## Integration Points
- Registered through `simple_object_xcoff_functions`.
- Supports generic `simple-object` read/write flows but not LTO debug-section copying.
- The `.go_export` special handling is an integration point specifically for Go-related metadata carried inside XCOFF csects.

## Risks
- The backend only recognizes a narrow subset of XCOFF magics, so other AIX object variants may be invisible to `simple-object`.
- The `.go_export` discovery logic depends on XCOFF symbol-table and auxiliary-entry conventions; malformed or unexpected csects can suppress or misplace that logical section.
- The writer is intentionally minimal and uses `"fake"` as the synthetic file-symbol name, so metadata fidelity is limited.
- Several write-side casts and helper selections are format-sensitive; mistakes there would affect 32/64-bit interoperability.

## Test and Build Signals
- 32-bit and 64-bit XCOFF layouts are handled explicitly rather than abstracted away, which is a strong signal that both paths matter operationally.
- The `.go_export` path includes many guard checks on symbol class, auxiliary count, csect type/class, and bounds, suggesting it was added to solve a real compatibility need.
- Like the COFF and Mach-O backends, the vtable exposes no `copy_lto_debug_sections` support.
