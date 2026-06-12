# Research: sources/llvm-project/compiler-rt/cmake/Modules/UseLibtool.cmake

## Purpose
This module configures CMake static-library creation to use Apple `libtool` instead of the default archiver. It is useful for Darwin universal/static archive workflows where `ranlib` and ordinary archivers can mishandle fat archives.

## Important APIs/Data Structures
It does not expose functions. It sets `CMAKE_LIBTOOL`, `LIBTOOL_NO_WARNING_FLAG`, `CMAKE_<lang>_CREATE_STATIC_LIBRARY`, and `CMAKE_RANLIB`. It also uses the global enabled language list from `get_property(languages GLOBAL PROPERTY ENABLED_LANGUAGES)`.

## Control Flow
The script searches for `libtool` using `xcrun -find libtool` first, then `find_program`. If found, it caches the path, probes `libtool -V` for cctools version, enables `-no_warning_for_no_symbols` for sufficiently new versions, and rewrites each enabled language's static-library creation rule. It then clears `CMAKE_RANLIB` because `libtool` already writes the archive table of contents. If `DYLD_LIBRARY_PATH` is set, it prefixes archive commands with that environment.

## Dependencies
The module depends on Apple-style tools: `xcrun`, `libtool`, and CMake language rule variables. It only has useful effect after languages have been enabled.

## Integration Points
Darwin compiler-rt builds include this where static libraries should be produced by cctools `libtool`. It affects all subsequently created static libraries for enabled languages in the current CMake scope.

## Risks
Overriding `CMAKE_<lang>_CREATE_STATIC_LIBRARY` is broad and can surprise unrelated targets if included too widely. The `DYLD_LIBRARY_PATH` wrapping builds a new list per language and could accumulate stale entries if reused carelessly. Non-Apple `libtool` variants may not accept the same flags.

## Test/Build Signals
Configure output reports `Found libtool - <path>`. Build commands for static libraries should use `libtool -static`. Incorrect setup appears as archive creation failures or post-install ranlib issues on universal archives.
