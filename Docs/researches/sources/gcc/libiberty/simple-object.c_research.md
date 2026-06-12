# Research: sources/gcc/libiberty/simple-object.c

## Purpose
This file is the format-neutral dispatcher and lifecycle manager for libiberty's `simple-object` subsystem. It provides a small API for probing object files, enumerating sections, collecting format attributes, constructing synthetic objects, and copying selected LTO-related debug sections into a new output object.

## Important APIs and Data Structures
The file operates on the internal structs declared in `simple-object-common.h` and routes work through backend vtables.

Key exported functions:
- `simple_object_internal_read`
- `simple_object_internal_write`
- `simple_object_start_read`
- `simple_object_find_sections`
- `simple_object_find_section`
- `simple_object_copy_lto_debug_sections`
- `simple_object_fetch_attributes`
- `simple_object_release_read`
- `simple_object_attributes_merge`
- `simple_object_release_attributes`
- `simple_object_start_write`
- `simple_object_write_create_section`
- `simple_object_write_add_data`
- `simple_object_write_to_file`
- `simple_object_release_write`

Important local pieces:
- `format_functions[]` orders backend probes as ELF, Mach-O, COFF, then XCOFF.
- `struct find_one_section_data` and `find_one_section` implement name-based section lookup on top of the generic enumerator.
- `handle_lto_debug_sections*` decides which sections are preserved and how names are rewritten during LTO debug extraction.

## Control Flow
Read path:
1. `simple_object_start_read` reads the first 16 bytes.
2. It iterates `format_functions[]` until a backend `match` returns private data.
3. It allocates a `simple_object_read` wrapper and stores descriptor, offset, backend pointer, and backend data.

Section query path:
- `simple_object_find_sections` delegates to the backend.
- `simple_object_find_section` wraps that iterator with a name-matching callback.

Write path:
1. `simple_object_fetch_attributes` asks the backend for a serializable attribute snapshot.
2. `simple_object_start_write` creates a write object and backend-private write state.
3. `simple_object_write_create_section` appends linked-list section descriptors.
4. `simple_object_write_add_data` appends owned or borrowed buffers to a section.
5. `simple_object_write_to_file` delegates final serialization to the backend.
6. `simple_object_release_write` frees section names, copied buffers, and backend state.

LTO debug copy path:
- Validate that the backend implements `copy_lto_debug_sections`.
- Fetch source attributes and create a destination writer.
- Ask the backend to populate destination sections using a rename/no-rename callback.
- Open the destination path and serialize the object.

## Dependencies
- Includes `config.h`, `libiberty.h`, `simple-object.h`, and `simple-object-common.h`.
- Uses POSIX file-descriptor I/O (`lseek`, `read`, `write`, `open`, `close`) plus `errno` and `fcntl` flags.
- Uses libiberty allocation helpers such as `XNEW`, `XNEWVEC`, `XCNEWVEC`, `XDELETE`, and `xstrdup`.

## Integration Points
- This is the sole common layer that all `simple-object-*.c` backends plug into.
- Descriptor-based I/O lets callers operate on archive members or subsection offsets rather than only standalone files.
- The LTO debug copy helper is the main cross-backend feature beyond raw read/write support.

## Risks
- Backend probe order matters; an incorrect `match` implementation could claim a file before the correct backend sees it.
- All object construction is buffered in section/data lists before backend serialization, which can increase memory usage for copied debug objects.
- `simple_object_copy_lto_debug_sections` opens the destination with mode `00777`, which is permissive and may rely on caller umask for safety.
- Error reporting is string-plus-errno based and intentionally sparse; callers need to preserve both values.

## Test and Build Signals
- Robust low-level I/O loops retry on `EINTR` and detect short reads/writes explicitly.
- The dispatcher only trusts backends that return non-NULL private state; "not recognized" is represented by `NULL` plus null error message.
- The explicit `copy_lto_debug_sections` capability check shows that not all backends implement feature parity.
