# Research: sources/gcc/libgfortran/io/list_read.c

## Purpose
Implements list-directed and namelist input for libgfortran. The file handles free-form tokenization, repeat counts, type-specific parsing, UTF-8 and internal-unit character access, array traversal, namelist object lookup, qualifier parsing, and DTIO dispatch during reads.

## Important APIs/Data Structures
- `list_formatted_read(st_parameter_dt *dtp, bt type, void *p, int kind, size_t size, size_t nelems)`: public entry for list-directed scalar/array reads.
- `finish_list_read(st_parameter_dt *dtp)`: cleanup hook after a list-directed transfer.
- `namelist_read(st_parameter_dt *dtp)`: public entry for namelist input.
- Worker selection: `set_workers`, `next_char_default`, `next_char_internal`, `next_char_utf8`, `push_char_default`, `push_char4`.
- Type parsers: `read_integer`, `read_logical`, `read_character`, `read_real`, `read_complex`.
- Namelist helpers: `nml_parse_qualifier`, `find_nml_node`, `nml_touch_nodes`, `nml_read_obj`, `nml_get_obj_data`.
- Core shared state lives in `st_parameter_dt.u.p` and `gfc_unit`, especially `saved_string`, `repeat_count`, `line_buffer`, `current_unit`, `last_char`, and namelist flags.

## Control Flow
- `list_formatted_read` loops over elements and delegates each element to `list_formatted_read_scalar`.
- `list_formatted_read_scalar` initializes worker functions, handles first-item and separator state, reuses saved values for repeat counts, dispatches to the parser for the requested `bt` kind, and finally copies the parsed value into the caller's destination.
- Character acquisition is abstracted through unit-specific worker functions so the same parser stack can operate on external streams, UTF-8 streams, internal scalar units, and internal array units.
- Separator handling (`eat_spaces`, `eat_separator`, `finish_separator`) is central. It encodes list-directed rules for commas, semicolons with `DECIMAL='COMMA'`, `/` termination, end-of-line continuation, and namelist comments.
- Numeric parsers build temporary token buffers in `saved_string`, then hand off conversion to helpers from `read.c` such as `convert_real`, `set_integer`, `set_unsigned`, `si_max`, and `us_max`.
- Repeat counts are handled explicitly before parsing the real value. For many types, one parsed value is stored in `dtp->u.p.value` and replayed across subsequent elements.
- `finish_list_read` flushes buffered state and consumes any trailing line content for external files while respecting DTIO child reads and EOF.
- `namelist_read` first scans for `&name`/`$name`, then repeatedly calls `nml_get_obj_data` until `/` or `&end`.
- `nml_get_obj_data` parses object names, qualifiers, substrings, and derived-type components, marks touched nodes, and calls `nml_read_obj`.
- `nml_read_obj` is the recursive engine that walks array sections and derived-type components, performs DTIO calls when present, copies parsed data into the real destination, and advances loop indices.

## Dependencies
- `io.h` supplies all state structures, enums, and helper prototypes.
- `fbuf.h` and `unix.h` provide byte-level reading, stream seeking, and list-buffer flushing.
- `read.c` exports the conversion helpers reused here.
- `write`/DTIO integration appears through `write_block`, `namelist_write`, `formatted_dtio`, and `gfc_class`.
- Internal unit array traversal depends on `next_array_record`, descriptor bounds/stride macros, and character-kind helpers.

## Integration Points
- This file is the bridge between high-level Fortran free-form input semantics and the lower-level stream/unit machinery.
- It relies on `st_parameter_dt` fields being initialized correctly by transfer setup code before entry.
- User-defined derived-type I/O hooks are invoked here for both list-directed class objects and namelist objects with DTIO procedures.
- The parser shares conversion rules with formatted input through helpers in `read.c`, which keeps numeric semantics aligned across different input styles.

## Risks
- This is one of the most stateful files in the subsystem. Parsing depends on many mutable flags in `dtp->u.p`, making local changes easy to break in distant paths.
- Separator rules are subtle because commas, semicolons, decimal-comma mode, comments, EOL handling, and namelist syntax all overlap.
- UTF-8, internal units, and character-kind-4 units each have specialized paths; regressions may only appear on less common encodings or internal-array use cases.
- Namelist support is recursive and highly permissive in error recovery, especially around partial data and object-name resynchronization, so maintenance errors can be hard to diagnose.
- Repeat-count replay, `saved_string` lifetime, and `line_buffer` reuse are manual-memory patterns with real bug surface.

## Test/Build Signals
- Strong conditional/runtime variability comes from `DECIMAL` mode, `compile_options.pedantic`, `bounds_check`, GNU extension flags, UTF-8 encoding, and internal-vs-external unit mode.
- The exported functions `list_formatted_read`, `finish_list_read`, and `namelist_read` are the build-visible anchors for this file.
- Error messages are item-count aware and standardized, which is a good signal that regression tests likely compare exact diagnostics.
- No test execution was performed here; useful validation targets would need to cover repeat counts, null values, UTF-8 characters, internal-array units, DTIO, derived-type namelist traversal, decimal-comma parsing, and error recovery after malformed input.
