# Research: sources/linux/drivers/thunderbolt/property.c

## Purpose

`property.c` implements Thunderbolt XDomain property directory parsing, formatting, copying, mutation, and lookup. It converts between the packed dword-oriented property block exchanged over Thunderbolt and in-memory `struct tb_property_dir` / `struct tb_property` lists used by kernel clients.

## Important APIs and Data Structures

- Packed wire structures: `struct tb_property_entry`, `struct tb_property_rootdir_entry`, and `struct tb_property_dir_entry`.
- Public parse/format lifecycle: `tb_property_parse_dir()`, `tb_property_format_dir()`, `tb_property_create_dir()`, `tb_property_free_dir()`, and `tb_property_copy_dir()`.
- Mutation helpers: `tb_property_add_immediate()`, `tb_property_add_data()`, `tb_property_add_text()`, `tb_property_add_dir()`, and `tb_property_remove()`.
- Lookup/iteration: `tb_property_find()` and `tb_property_get_next()`.
- Uses property types from `<linux/thunderbolt.h>`: directory, data, text, value, and unknown.

## Control Flow

Parsing starts with `tb_property_parse_dir()`, which verifies the root magic and length, then recursively parses directory entries. Each packed entry is validated for type-specific length and range constraints. Keys are decoded from two big-endian dwords, directories recurse into nested blocks, data and text allocate copied buffers, text is forced to end in NUL, and value entries store the immediate value.

Formatting first computes directory and data lengths. With `block == NULL`, `tb_property_format_dir()` returns the required dword count. Otherwise `__tb_property_format_dir()` writes root or child directory headers, serializes entries, lays data/text immediately after entries, places nested directories after directory-local data with padding, and writes all dword data in big-endian format.

Copy and add helpers allocate independent in-memory objects and link them into directory lists. Freeing recurses through child directories and releases data/text buffers.

## Dependencies

- Linux slab, string, UUID, error helpers, list primitives, and endian conversion helpers.
- `<linux/thunderbolt.h>` for public property object definitions, key size, and property type enum.
- Exported symbols are used by XDomain and service code outside this file.

## Integration Points

- XDomain services use this module to advertise and consume properties across a Thunderbolt link.
- The packed format is designed for Thunderbolt property blocks, so callers can query required size, allocate a block, format it, and send it over the fabric.
- Lookup helpers allow higher-level protocols to find named properties without knowing the packed binary format.

## Risks

- Recursive parse/format trusts directory lengths after validation; malformed nested offsets or excessive nesting can cause allocation failures or parse rejection.
- `tb_property_remove()` unlinks and frees only the property object, but unlike `tb_property_free()` it does not free nested data/text/dir payloads, so callers must avoid using it on owned complex properties unless that behavior is intended.
- Text copy in `tb_property_copy_dir()` uses `strcpy()` into a buffer sized by stored length; this assumes existing text properties are correctly NUL-terminated.
- Key validation only limits string length to `TB_PROPERTY_KEY_SIZE`; duplicate keys are not rejected.
- Packed format is big-endian dword data for keys/data/text, so callers must not bypass the provided helpers.

## Test and Build Signals

- Build validates exported symbols and Thunderbolt property type definitions.
- Round-trip tests should parse, format, and reparse directories containing immediate, data, text, and nested directory properties.
- Boundary tests should cover invalid root magic, out-of-range offsets, invalid value lengths, maximum key length, non-dword-aligned text/data input, and `block == NULL` sizing.
- Memory tests should exercise parse failure paths and recursive free/copy behavior.
