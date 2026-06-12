# Research: sources/gcc/libiberty/simple-object-mach-o.c

## Purpose
This file implements the `simple-object` backend for Mach-O object files. Beyond basic read/write support, it carries GNU-specific extensions that let libiberty represent multiple logical sections inside wrapped Mach-O sections and preserve long section names that exceed Mach-O's fixed 16-byte section-name field.

## Important APIs and Data Structures
On-disk structures:
- `mach_o_header_32`, `mach_o_header_64`
- `mach_o_load_command`
- `mach_o_segment_command_32`, `mach_o_segment_command_64`
- `mach_o_section_32`, `mach_o_section_64`

Backend-private state:
- `struct simple_object_mach_o_read`: selected segment name, magic, endianness, CPU type/subtype, command count, flags, and reserved field.
- `struct simple_object_mach_o_attributes`: write-relevant subset.

GNU extension constants:
- `GNU_SECTION_NAMES`
- `GNU_WRAPPER_SECTS`
- `GNU_WRAPPER_INDEX`
- `GNU_WRAPPER_NAMES`

Primary backend functions:
- `simple_object_mach_o_match`
- `simple_object_mach_o_find_sections`
- `simple_object_mach_o_fetch_attributes`
- `simple_object_mach_o_attributes_merge`
- `simple_object_mach_o_start_write`
- `simple_object_mach_o_write_to_file`

## Control Flow
Match path:
- Detect big- or little-endian Mach-O magic.
- Reject 64-bit objects when 64-bit integer support is unavailable.
- Require a caller-provided segment name and bound it to 16 bytes.
- Read the header and reject non-`MH_OBJECT` files.

Section enumeration:
- Iterate Mach-O load commands.
- For segment commands, read all contained section headers and hand them to `simple_object_mach_o_segment`.
- `simple_object_mach_o_segment` filters sections by the requested segment name, then optionally interprets GNU extension sections:
  - wrapper data section
  - wrapper index table
  - wrapper name table
  - long-name string table
- If wrapping is present, it expands one physical wrapper section into multiple logical callback sections using the index/name tables.

Write path:
- `simple_object_mach_o_write_segment` streams section data first, then emits either:
  - one normal Mach-O section header per input section, or
  - three GNU extension sections (`__wrapper_sects`, `__wrapper_names`, `__wrapper_index`) when `sobj->segment_name` is set
- `simple_object_mach_o_write_header` finally emits a single `LC_SEGMENT`/`LC_SEGMENT_64` command and the object header.

## Dependencies
- Includes `config.h`, `libiberty.h`, `simple-object.h`, and `simple-object-common.h`.
- Uses the shared endian helpers and optional 64-bit fetch/store helpers.
- Uses standard allocation/string utilities.

## Integration Points
- Registered through `simple_object_mach_o_functions`.
- Depends on the common layer passing a segment name when opening or creating Mach-O objects; unlike ELF/COFF/XCOFF, that segment name is part of the backend contract.
- The GNU wrapper extension is the main mechanism for mapping the framework's arbitrary section list onto Mach-O's stricter naming/storage model.

## Risks
- The backend cannot operate meaningfully without a segment name; callers that omit it get a hard error even if the file is otherwise Mach-O.
- GNU wrapper/long-name support is nonstandard. Objects written this way are intended for toolchain internals, not necessarily for generic Mach-O consumers.
- Section naming is lossy or ambiguous when input names are not in the expected `segment,section` form and wrapper mode is not used.
- The writer assumes an MH_OBJECT with a single anonymous segment and omits symbol-table load commands, which limits interoperability with richer Mach-O producers.

## Test and Build Signals
- Build-time support for 64-bit Mach-O depends on `UNSIGNED_64BIT_TYPE`.
- The file performs strong structural validation of wrapper sections: partial presence of the GNU wrapper triplet is treated as an error.
- The vtable exports no `copy_lto_debug_sections`, making the backend's feature boundary explicit.
