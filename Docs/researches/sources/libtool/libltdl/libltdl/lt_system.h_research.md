# Research: sources/libtool/libltdl/libltdl/lt_system.h

## Purpose
This header is libltdl’s low-level portability layer. It normalizes common constants, statement macros, symbol visibility, Windows detection, path separators, and text-mode/file/string helper macros across platforms.

## Important APIs/data structures
- Portable constants: `EXIT_SUCCESS`, `EXIT_FAILURE`, `LT_FILENAME_MAX`, `LT_EOS_CHAR`.
- Language-linkage macros: `LT_BEGIN_C_DECLS`, `LT_END_C_DECLS`.
- Statement-wrapper macros: `LT_STMT_START`, `LT_STMT_END`.
- Export/visibility macro `LT_SCOPE`.
- Platform path/file macros: `LT_DIRSEP_CHAR`, `LT_PATHSEP_CHAR`, `LT_READTEXT_MODE`.
- Symbol helper macros: `LT_DLSYM_CONST`, `LT_STR`, `LT_CONC`, `LT_CONC3`.
- Windows canonicalization logic for `__WINDOWS__` and `__CYGWIN__`.

## Control flow
The file’s logic is entirely preprocessor-driven. It first supplies fallback constants, then branches on compiler and platform macros to choose safe statement-expression wrappers, dynamic symbol constness, canonical Windows/Cygwin detection, DLL import/export behavior, and path separator conventions. Those definitions are then consumed by essentially every other libltdl header and source file.

## Dependencies
- Standard headers `<stddef.h>`, `<stdlib.h>`, and `<sys/types.h>`.
- Compiler predefined macros such as `__GNUC__`, `__STRICT_ANSI__`, `_WIN32`, and `__CYGWIN__`.

## Integration points
- Included directly or indirectly by all the other libltdl headers in this work item.
- Loader backends rely on `LT_SCOPE`, `LT_EOS_CHAR`, and platform canonicalization established here.

## Risks
- Small changes here can have project-wide portability consequences.
- Macro-heavy platform detection can be brittle when new compilers or environments define overlapping Windows/Cygwin symbols differently.
- `LT_FILENAME_MAX` is a fixed heuristic rather than a probed platform limit.

## Test/build signals
- Cross-platform compilation success is the primary signal.
- Windows-specific loader sources and headers depend on these canonicalized macros to build the correct code paths.
