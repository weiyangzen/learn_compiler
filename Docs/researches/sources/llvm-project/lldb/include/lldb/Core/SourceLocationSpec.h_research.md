# Research: sources/llvm-project/lldb/include/lldb/Core/SourceLocationSpec.h

## Purpose
Represents a source location query consisting of a file, optional line, optional column, and matching options for inline expansion and exactness.

## Important APIs/Data Structures
`SourceLocationSpec` wraps a `Declaration` and booleans `m_check_inlines` and `m_exact_match`. Public accessors expose `GetFileSpec`, `GetLine`, `GetColumn`, `GetCheckInlines`, `GetExactMatch`, plus `Dump`, `GetString`, equality, and ordering.

## Control Flow
Callers construct the spec from a `FileSpec` and optional line/column. Lookup code can inspect whether inline locations should be considered and whether source matching must be exact. Formatting code uses `Dump` or `GetString`.

## Dependencies
Depends on `Declaration`, `FileSpec`, `Stream`, and optional integer values.

## Integration Points
Used by breakpoint/source lookup surfaces that need a normalized file-line-column request independent of command parsing.

## Risks
Optional line and column semantics must remain clear; no line is different from line zero. Exact-match and inline flags affect user-visible breakpoint placement.

## Test/Build Signals
Header inclusion should validate `Declaration` and `FileSpec` integration. Tests should compare string rendering, ordering, equality, and lookup behavior for missing line/column values.
