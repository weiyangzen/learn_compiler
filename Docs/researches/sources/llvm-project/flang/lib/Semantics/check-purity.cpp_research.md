# Research: sources/llvm-project/flang/lib/Semantics/check-purity.cpp

## Purpose

This file implements `PurityChecker`, a small semantic visitor that enforces selected Fortran purity constraints during parse-tree traversal. It reports image control statements inside pure subprograms, rejects nested internal subprograms beyond the supported depth, and requires internal subprograms nested inside a pure subprogram to also be pure.

## Important APIs/Data Structures

- `PurityChecker::Enter(const parser::ExecutableConstruct&)` checks executable constructs and diagnoses image control statements when the current traversal point is inside a pure subprogram.
- `Enter`/`Leave` overloads for `parser::SubroutineSubprogram` and `parser::FunctionSubprogram` extract the prefix-spec list from the initial statement and call `Entered`/`Left`.
- `Enter`/`Leave` for `parser::MainProgram` adjust the current nesting depth.
- `InPureSubprogram()` returns true when `pureDepth_` is set and the current depth is at or below that pure subprogram.
- `HasPurePrefix()` scans `parser::PrefixSpec` values and treats `PURE` or `ELEMENTAL` as pure unless an `IMPURE` prefix appears.
- `Entered(parser::CharBlock, const std::list<parser::PrefixSpec>&)` enforces internal-subprogram nesting and purity inheritance before incrementing depth.
- `Left()` decrements depth and clears `pureDepth_` when leaving the pure subprogram that established it.

The checker state is only `context_`, `depth_`, and `pureDepth_`.

## Control Flow

Traversal begins outside any subprogram with `depth_ == 0` and `pureDepth_ == -1`. Entering the main program increments `depth_`, so contained subprograms appear at deeper nesting levels. Entering a function or subroutine reads its prefix specs and calls `Entered`.

`Entered` first diagnoses an internal subprogram containing another internal subprogram when `depth_ == 2`. It then checks prefixes. If the new subprogram has a pure or elemental prefix and no impure prefix, it establishes `pureDepth_` if no outer pure subprogram has already done so. If the new subprogram is not pure but `InPureSubprogram()` is already true, it reports that an internal subprogram of a pure subprogram must also be pure. Finally it increments `depth_`.

Leaving a function or subroutine calls `Left`, which decrements `depth_` and clears `pureDepth_` if the traversal just left the subprogram that set it. While inside a pure subprogram, every executable construct is tested with `IsImageControlStmt`; image control statements are diagnosed at `GetImageControlStmtLocation(exec)`.

## Dependencies

This file includes `check-purity.h`, parser parse-tree definitions, and `flang/Semantics/tools.h`. The important external helpers are `IsImageControlStmt`, `GetImageControlStmtLocation`, parser tuple layouts for subprogram statements and prefix specs, and `SemanticsContext` diagnostics.

## Integration Points

- `PurityChecker` is intended to run as part of semantic parse-tree traversal through `BaseChecker` visitor hooks declared in the header.
- It relies on parsed prefix specs (`PURE`, `IMPURE`, `ELEMENTAL`) rather than symbol attributes.
- Diagnostics are emitted through `context_.Say` or `context_.messages().Say`, integrating with the normal Flang semantic diagnostic stream.
- The executable-construct check delegates actual classification of image control statements to shared semantic tools.

## Risks

- The depth model is compact and assumes the visitor sees main program, function, and subroutine nodes in a predictable order. Changes to traversal order or newly represented subprogram-like nodes could require updates.
- `pureDepth_` tracks only the first active pure subprogram. This matches the current inheritance check but can be easy to break if deeper nesting rules change.
- `HasPurePrefix()` returns false immediately for `IMPURE`, so the handling of conflicting or reordered prefixes depends on parser/semantic assumptions elsewhere.
- The file checks only a subset of purity restrictions; future maintainers should not assume this is a complete implementation of all Fortran pure-procedure constraints.

## Test/Build Signals

- Build signal: parser tuple access for `SubroutineSubprogram` and `FunctionSubprogram` must remain compatible with the extraction of `Statement<SubroutineStmt>`, `Statement<FunctionStmt>`, and prefix-spec lists.
- Semantic tests should cover image control statements in pure functions/subroutines, elemental procedures treated as pure, impure procedures not treated as pure, non-pure internal procedures inside pure procedures, pure internal procedures inside pure procedures, and nested internal subprogram rejection.
- Tests should also cover main-program containment because `MainProgram` changes `depth_` and therefore affects the internal-subprogram depth diagnostics.
