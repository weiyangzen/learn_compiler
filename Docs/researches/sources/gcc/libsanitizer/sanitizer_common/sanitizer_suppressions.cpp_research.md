# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_suppressions.cpp

## Purpose
This file parses suppression specifications from strings or files and matches runtime events against them. It is the common suppression engine shared by sanitizer features that need wildcard-based filtering.

## Important APIs/Data Structures
`SuppressionContext` implements `ParseFromFile`, `Parse`, `Match`, `SuppressionCount`, `HasSuppressionType`, `SuppressionAt`, and `GetMatched`. Helper functions `FindFile`, `GetPathAssumingFileIsRelativeToExec`, and `StripPrefix` support locating files and recognizing suppression types.

## Control Flow
`ParseFromFile` resolves relative paths against the executable location when necessary, reads the file contents, and hands them to `Parse`. `Parse` tokenizes line-by-line, skips whitespace and comments, validates the `type:` prefix against the configured list, allocates a copy of the template, and stores it; `Match` later freezes further parsing via `can_parse_`, checks type presence, and searches for the first template where `TemplateMatch` succeeds.

## Dependencies
It depends on internal allocation, common flags, file/path helpers, libc string utilities, and `TemplateMatch` from `sanitizer_common.cpp`. File loading uses `ReadFileToBuffer`.

## Integration Points
Sanitizer-specific suppression systems instantiate `SuppressionContext` with their supported type names and then query matches at runtime. `GetMatched` exposes hit-count-based reporting once other code increments `Suppression::hit_count`.

## Risks
The parser is intentionally fatal on unknown suppression types or unreadable files, so configuration mistakes stop the runtime. After the first `Match`, further parsing is forbidden by `can_parse_`, which protects consistency but can surprise callers that try to merge suppressions late.

## Test/Build Signals
Useful tests cover comments, whitespace trimming, relative-file discovery, unknown-type failures, wildcard matching, and the parse-after-match guard. Runtime suppression reports should also confirm matched entries are discoverable through `GetMatched`.
