# Research: sources/gcc/libiberty/simple-object-common.h

## Purpose
This header defines the shared internal object model and byte-order helpers used by the `simple-object` framework. It is the contract between the format-neutral dispatcher in `simple-object.c` and the format-specific backends for COFF, ELF, Mach-O, and XCOFF.

## Important APIs and Data Structures
Core opaque carrier structs:
- `struct simple_object_read_struct`: open input object with file descriptor, base offset, backend vtable, and backend-private data.
- `struct simple_object_attributes_struct`: captured format attributes with vtable and backend-private data.
- `struct simple_object_write_struct`: object-under-construction with backend vtable, optional segment name, linked list of sections, and backend-private data.

Write-side section model:
- `struct simple_object_write_section_struct`: section name, requested alignment, and linked list of data buffers.
- `struct simple_object_write_section_buffer`: one appended byte slice plus optional owned copy for cleanup.

Backend dispatch table:
- `struct simple_object_functions` defines `match`, `find_sections`, `fetch_attributes`, `attributes_merge`, `start_write`, `write_to_file`, `copy_lto_debug_sections`, and corresponding release hooks.

Shared helpers:
- `simple_object_internal_read` / `simple_object_internal_write` declarations
- Endian fetch/store inline helpers for 16-, 32-, and optional 64-bit quantities
- `ulong_type`, widened to a 64-bit type when `UNSIGNED_64BIT_TYPE` is available

## Control Flow
This header itself has no runtime control flow, but it encodes the framework's lifecycle:
1. A backend `match` function claims a file and builds read-private data.
2. Section enumeration and attribute extraction happen through the vtable.
3. A write object accumulates linked-list sections and data buffers.
4. The backend serializes the final file with `write_to_file`.

The inline fetch/store helpers centralize endian decoding for all backends, keeping format readers/writers mostly table-driven.

## Dependencies
- Assumes public `simple-object.h` typedefs such as `simple_object_read` and `simple_object_write_section`.
- Depends on `off_t`, `size_t`, and `UNSIGNED_64BIT_TYPE` build configuration.

## Integration Points
- Every `simple-object-*.c` backend in this work item includes this header.
- `simple-object.c` relies on the vtable shape and struct fields defined here.
- The endian helpers are the common low-level API used throughout COFF/ELF/Mach-O/XCOFF parsing and serialization.

## Risks
- The header exposes a strict ownership model for write buffers; misuse of `free_buffer` or section lists would corrupt cleanup in `simple-object_release_write`.
- `ulong_type` is configuration-sensitive; unsupported 64-bit object variants are rejected in backends when the type is unavailable.
- The design is intentionally low-level and descriptor-based, so there is little type safety around backend-private `void *data`.

## Test and Build Signals
- Presence of both fetch and store helpers for endian conversions shows the framework is expected to both read and synthesize object files.
- `SIMPLE_OBJECT_MATCH_HEADER_LEN` fixes the format probe contract at 16 bytes, a key invariant for backend matching.
- Conditional 64-bit helpers are a strong build signal: some backends support large formats only when `UNSIGNED_64BIT_TYPE` is configured.
