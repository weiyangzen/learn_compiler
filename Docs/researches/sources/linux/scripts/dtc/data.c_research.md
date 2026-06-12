# Research: sources/linux/scripts/dtc/data.c

## Purpose
`data.c` implements the mutable binary data buffer and marker list used for device tree property values. It supports copying data, appending typed values, alignment, marker insertion, and merging parsed fragments.

## Important APIs/Data Structures
The core structures come from `dtc.h`: `struct data` with `len`, `val`, and `markers`, and `struct marker` with type, offset, reference, and next pointer. Key functions include `data_grow_for()`, `data_copy_escape_string()`, `data_append_integer()`, `data_merge()`, `data_add_marker()`, `data_insert_at_marker()`, `data_insert_data()`, and `alloc_marker()`.

## Control Flow
Most operations take a `struct data` by value and return the updated value. Growth reallocates buffers as needed, append operations write bytes and advance length, marker operations append or splice marker lists, and merge operations append second-buffer bytes then offset-adjust transferred markers.

## Dependencies
It depends on `dtc.h`, `util.h` allocation helpers, libfdt endian conversion macros, and escape parsing through `get_escape_char()`.

## Integration Points
The lexer and parser use these helpers to build strings, byte arrays, integer cells, references, labels, and `/incbin/` data. Later checks and serializers consume markers for phandle/path fixups, labels, and type annotations.

## Risks
Buffer ownership is manual: `data_merge()` transfers markers from the second data object and clears them before freeing, so callers must respect ownership. `data_grow_for()` doubles from requested extension size rather than current size; zero-length cases are explicitly handled. Marker offsets must remain consistent after insertion or serialization can corrupt references.

## Test/Build Signals
Signals are correct big-endian cell encoding, preserved marker offsets after append/insert/merge, and correct escaped string NUL termination. Tests should cover all integer widths, `/incbin/` data, label markers, phandle markers, and alignment padding.
