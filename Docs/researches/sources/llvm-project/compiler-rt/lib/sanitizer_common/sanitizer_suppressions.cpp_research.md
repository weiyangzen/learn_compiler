# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_suppressions.cpp

## Purpose
Implements suppression file loading, parsing, wildcard matching, and matched-suppression collection.

## Important APIs/Data Structures
- `GetPathAssumingFileIsRelativeToExec` resolves relative suppression paths next to the executable.
- `SuppressionContext::ParseFromFile`, `Parse`, `Match`, `HasSuppressionType`, and `GetMatched` implement the public API.
- Parsed suppressions are stored in an internal vector with duplicated type/template strings.

## Control Flow
`ParseFromFile` tries the requested filename, then a path relative to the executable when needed. `Parse` scans lines, strips comments/whitespace, splits `type:template`, validates supported types, and stores suppressions. `Match` scans suppressions of the requested type, applies wildcard matching, marks hits, and returns the matched entry.

## Dependencies
Depends on sanitizer file reading, process-name/path helpers, internal allocation, string utilities, report functions, and wildcard matching from common code.

## Integration Points
Sanitizer options pass suppression files into this context; report filters and interceptors call `Match` to suppress diagnostics.

## Risks
Malformed lines cause warnings or fatal checks depending on condition. Relative path resolution relies on executable path availability. Templates are simple wildcard patterns, not regexes, which can surprise users.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Tests should validate matching side effects (`matched`, `hit_count`), duplicate suppressions, unsupported type diagnostics, and executable-relative file lookup.
