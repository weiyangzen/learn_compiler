# Research: sources/linux/tools/perf/util/libdw.c

## Purpose
Implements optional elfutils libdwfl-backed address-to-line and inline-frame resolution for perf DSOs.

## Important APIs/Data Structures
Uses `offline_callbacks` for Dwfl module lookup and caches a `Dwfl *` on each DSO through `dso__libdw_dwfl()`. `struct libdw_a2l_cb_args` collects inline-node output, symbols, and line/function data. Public APIs are `dso__free_libdw()` and `libdw__addr2line()`.

## Control Flow
The DSO helper creates a Dwfl session, reports the offline ELF path as a module, and caches it. Addr2line adjusts the address by map offset, queries the module for source line/function, optionally resolves inlined scopes with `dwarf_getscopes()`, appends inline nodes, and returns file/line/function information to the caller.

## Dependencies
Depends on elfutils libdw/libdwfl, perf DSO/symbol/inline-list helpers, and Linux zalloc utilities.

## Integration Points
Used by perf symbolization paths as a DWARF-capable addr2line backend, especially for inline call chains.

## Risks
Dwfl cache lifetime is tied to DSO cleanup; missing cleanup leaks libdw state. Source path/function strings need duplication where appropriate. Inline-scope traversal depends on valid DWARF and can fail silently for stripped or malformed files.

## Test/Build Signals
Build depends on `HAVE_DWARF_SUPPORT`. Runtime signals are resolved file/line/function names and inline nodes for binaries with DWARF. Tests should include missing DWARF, inlined functions, DSO offset handling, and repeated lookups using the cached Dwfl.
