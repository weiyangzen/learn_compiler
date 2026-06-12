# Research: sources/llvm-project/lldb/source/Core/SourceLocationSpec.cpp

## Purpose

`SourceLocationSpec.cpp` implements a compact source-location query object made from a `Declaration`, inline-search behavior, and exact-match behavior. It is used where LLDB needs to compare, print, or pass source file/line/column constraints.

## Important APIs and Data Structures

- `SourceLocationSpec` stores `m_declaration`, `m_check_inlines`, and `m_exact_match`.
- Constructor inputs are `FileSpec`, line, optional column, `check_inlines`, and `exact_match`; absent columns are stored as `LLDB_INVALID_COLUMN_NUMBER`.
- Boolean, equality, inequality, and ordering operators wrap declaration validity and `Declaration::Compare`.
- `Equal(lhs, rhs, full)` can compare either full state or only file and line.
- `Dump()`, stream insertion, and `GetString()` provide diagnostics.

## Control Flow

Construction normalizes the optional column into a declaration. `operator bool()` reports declaration validity. Full equality includes declaration, inline behavior, and exact-match behavior. Non-full equality intentionally ignores column and flags. `GetLine()` and `GetColumn()` convert LLDB invalid sentinel values into `std::nullopt`.

## Dependencies

The file depends on `SourceLocationSpec.h`, `Declaration`, `FileSpec`, `Stream`, `StreamString`, LLDB invalid line/column constants, and `llvm::toStringRef`.

## Integration Points

Source-location specs feed breakpoint resolution, source lookup, and command code that needs reusable file/line/column constraints. Stream dumping integrates with LLDB diagnostics and command output.

## Risks

The non-full equality path ignores column and flags by design; callers needing column-sensitive matching must request full comparison. Sentinel conversion must remain consistent with `Declaration` and LLDB constants. Ordering only uses declaration comparison, so containers ordered by `SourceLocationSpec` do not distinguish inline or exact-match flags.

## Test/Build Signals

Build signals include users of source-location specs and declaration comparison compiling cleanly. Runtime signals include file/line breakpoint matching with and without inline checks, column-present and column-absent cases, string dumping, and stable ordering/equality behavior in collections.
