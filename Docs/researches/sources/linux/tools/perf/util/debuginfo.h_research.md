# Research: sources/linux/tools/perf/util/debuginfo.h

## Purpose
`debuginfo.h` declares perf's DWARF debuginfo wrapper and provides no-libdw stubs. It gives callers one interface for opening debug information, freeing it, obtaining module text offsets, and optionally retrieving source paths via debuginfod.

## Important APIs/Data Structures
- With `HAVE_LIBDW_SUPPORT`, `struct debuginfo` stores `Dwarf *`, `Dwfl_Module *`, `Dwfl *`, address bias, and build-id pointer.
- `debuginfo__new()`, `debuginfo__delete()`, and `debuginfo__get_text_offset()` are the main DWARF APIs.
- Without libdw, `struct debuginfo` is empty and the functions return `NULL`, no-op, or `-EINVAL`.
- `get_source_from_debuginfod()` is declared when enabled and otherwise returns `-ENOTSUP`.

## Control Flow
The header gates real DWARF operations behind compile-time feature macros. Callers can compile regardless of libdw or debuginfod availability and receive explicit unsupported behavior from stubs.

## Dependencies
- Includes errno and compiler annotations.
- Pulls `dwarf-aux.h` only when libdw support is enabled.

## Integration Points
- Included by `debuginfo.c` and by perf code that needs DWARF-backed probe/source information.
- Stubs allow higher-level code to keep a single code path with runtime checks for `NULL` or negative errors.

## Risks
- Callers must not dereference `struct debuginfo` fields unless `HAVE_LIBDW_SUPPORT` is active and `debuginfo__new()` succeeded.
- `typedef void Dwarf_Addr` in the stub path prevents accidental value use but can surprise generic code.

## Test/Build Signals
- Build both feature combinations: with libdw/debuginfod and without them.
- Runtime tests should confirm unsupported configurations fail gracefully with `NULL`, `-EINVAL`, or `-ENOTSUP`.
