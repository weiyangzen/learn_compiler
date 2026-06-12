# Research: sources/gcc/libiberty/simple-object-coff.c

## Purpose
This file implements the `simple-object` backend for COFF, including Windows PE-style COFF and the larger BigObj variant. It can recognize relocatable COFF objects, enumerate sections, snapshot format attributes, and synthesize a new debug-style object file with section data and a minimal symbol/string table.

## Important APIs and Data Structures
On-disk structure definitions cover:
- `external_filehdr`
- `external_filehdr_bigobj`
- `external_scnhdr`
- `external_syment` / `external_syment_bigobj`
- `external_auxent` / `external_auxent_bigobj`

Backend-private state:
- `struct simple_object_coff_read`: machine magic, endianness, BigObj flag, section count, symbol table location/count, flags, and section-header offset.
- `struct simple_object_coff_attributes`: write-relevant subset of those attributes.

Important backend functions:
- `simple_object_coff_match`
- `simple_object_coff_find_sections`
- `simple_object_coff_fetch_attributes`
- `simple_object_coff_attributes_merge`
- `simple_object_coff_start_write`
- `simple_object_coff_write_to_file`

Support helpers:
- `simple_object_coff_read_strtab`
- `simple_object_coff_write_filehdr`
- `simple_object_coff_write_filehdr_bigobj`
- `simple_object_coff_write_scnhdr`

## Control Flow
Match/read path:
- Inspect the initial bytes for either a known COFF machine magic or the BigObj signature/GUID.
- Reject non-relocatable objects by checking `f_flags` against `non_object_flags`.
- Capture file layout metadata into `simple_object_coff_read`.

Section enumeration:
- Read all section headers.
- Decode short names directly from `s_name`.
- For names of the form `/<decimal>`, lazily load the COFF string table and resolve long names.
- Invoke the framework callback with section name, file offset, and size.

Write path:
- Count sections and stream their payloads to the output descriptor with requested alignment padding.
- Emit one section header per section, using the string table for long names.
- Build a small symbol table containing one `.file` symbol plus one static section symbol per output section, each with one auxiliary entry.
- Emit the COFF or BigObj file header last once final counts and offsets are known.

## Dependencies
- Includes `config.h`, `libiberty.h`, `simple-object.h`, and `simple-object-common.h`.
- Uses endian helpers from `simple-object-common.h`.
- Uses standard libc allocation/string routines and `errno`.

## Integration Points
- Registered through `simple_object_coff_functions` for use by `simple-object.c`.
- Consumes generic section/data lists produced by the common layer and serializes them as COFF.
- Does not implement `copy_lto_debug_sections`, so COFF objects do not participate in the LTO debug-copy helper through this backend.

## Risks
- COFF identification is heuristic because the format has many target-specific magic numbers and no universal signature; this backend only recognizes a small set of Windows-oriented magics plus BigObj.
- The writer synthesizes a minimal symbol table with placeholder source filename `"fake"`, which is enough for tooling compatibility but not a lossless reproduction of original metadata.
- Long-name handling depends on decimal offsets stored in fixed-width section name slots; malformed offsets are treated as hard errors.
- Alignment handling in the writer truncates representable section alignment to the PE flag encoding limit.

## Test and Build Signals
- BigObj support is a notable capability signal: 32-bit section counts and larger symbol entries are handled distinctly.
- Non-relocatable files are rejected early via flag checks, which is an important behavior test point.
- The backend exports `NULL` for `copy_lto_debug_sections`, making feature support explicit in the vtable.
