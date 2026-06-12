# Research: sources/linux/scripts/dtc/srcpos.c

## Purpose
`srcpos.c` manages source-file stacks, include search paths, dependency-file output, and source-position formatting for dtc diagnostics and parser locations.

## Important APIs/Data Structures
- File APIs: `srcfile_relative_open()`, `srcfile_push()`, `srcfile_pop()`, `srcfile_add_search_path()`.
- Position APIs: `srcpos_update()`, `srcpos_copy()`, `srcpos_extend()`, `srcpos_free()`, `srcpos_string()`, `srcpos_string_first()`, `srcpos_string_last()`.
- Diagnostic APIs: `srcpos_verror()`, `srcpos_error()`, `srcpos_set_line()`.
- Globals: `FILE *depfile`, `struct srcfile_state *current_srcfile`.
- Internal `struct search_path` stores include directories; `MAX_SRCFILE_DEPTH` prevents runaway include recursion.

## Control Flow
File opening first tries the current source file's directory, then the configured search path, with `-` mapped to stdin. `srcfile_push()` opens a file, records its directory and line/column state, links it to the previous file, and records the initial path for shortened diagnostics. `srcfile_pop()` restores the previous source file after closing. The lexer calls `srcpos_update()` with consumed text to update line and column ranges. Formatting helpers turn chained source positions into strings for diagnostics, optionally shortening paths relative to the first source.

## Dependencies
- Includes `dtc.h`, `srcpos.h`, and standard I/O.
- Uses utility helpers such as `xmalloc()`, `xstrdup()`, `xasprintf()`, `join_path()`, `fprint_path_escaped()`, and `die()`.
- Cooperates with parser location macros declared in `srcpos.h`.

## Integration Points
- Used by the dtc lexer/parser to track file, line, and column for tokens and grammar productions.
- Dependency output integrates with build systems by appending opened file names to `depfile`.
- Diagnostic paths are consumed by warnings and errors throughout dtc.

## Risks
- `srcfile_pop()` intentionally leaks `srcfile_state` objects because parser locations may retain pointers; this is acceptable for short-lived dtc runs but important for long-lived embedding.
- Include recursion is capped at 200 levels; deeply generated include graphs can fail.
- Path shortening depends on the first input path and may produce less helpful names for unusual include layouts.
- `srcpos_set_line()` mutates current file state for preprocessor line directives and must be called only when a source file is active.

## Test/Build Signals
- Build signal: lexer/parser objects link against source-position APIs.
- Functional signal: diagnostics point to correct file/line/column across nested includes and preprocessor line changes.
- Dependency signal: include files opened through relative paths are emitted to `depfile` with escaped paths.
- Error signal: missing includes and excessive include nesting produce fatal diagnostics.
