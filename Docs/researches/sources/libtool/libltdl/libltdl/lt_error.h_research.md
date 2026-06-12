# Research: sources/libtool/libltdl/libltdl/lt_error.h

## Purpose
This header defines libltdl’s stable error-code table and exposes helper APIs that custom module loaders can use to report textual or coded failures back through libltdl.

## Important APIs/data structures
- `lt_dlerror_table` macro pairs symbolic names with diagnostic strings.
- Enum expansion creates `LT_ERROR_*` constants and terminal `LT_ERROR_MAX`.
- `LT_ERROR_LEN_MAX` records the maximum expected error-string length.
- Loader-facing helpers: `lt_dladderror(const char *diagnostic)` and `lt_dlseterror(int errorcode)`.

## Control flow
The file uses macro expansion to guarantee that the order of enum values matches the order of diagnostic strings maintained elsewhere. Custom loaders can either set a free-form message with `lt_dladderror` or choose a canonical code with `lt_dlseterror`; internal helpers such as `LT__SETERROR` in `lt__private.h` build on the same table.

## Dependencies
- Includes `<libltdl/lt_system.h>` for `LT_SCOPE` and language linkage helpers.

## Integration points
- `lt__private.h` derives `LT__STRERROR` from these symbolic names.
- Loader backends in this subset map platform failures onto codes like `CANNOT_OPEN`, `CANNOT_CLOSE`, and `SYMBOL_NOT_FOUND`.

## Risks
- `LT_ERROR_LEN_MAX` must stay in sync with the longest table entry, or fixed-size buffers elsewhere may become undersized.
- The table is append-order sensitive; reordering would desynchronize stored codes and messages.
- The header exposes both free-form and coded error entry points, so consistency of diagnostics depends on loader discipline.

## Test/build signals
- Runtime error messages surfaced by libltdl are the key signal that this table is wired correctly.
- Compilation/linkage of custom loaders using `lt_dladderror` or `lt_dlseterror` validates the interface.
