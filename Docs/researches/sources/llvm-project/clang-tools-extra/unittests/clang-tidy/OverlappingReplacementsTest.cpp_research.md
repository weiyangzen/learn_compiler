# Research: sources/llvm-project/clang-tools-extra/unittests/clang-tidy/OverlappingReplacementsTest.cpp

## Purpose
This file tests clang-tidy handling of overlapping fix-it replacements. It creates small synthetic checks whose diagnostics intentionally produce nested, adjacent, identical, or conflicting replacements, then verifies the final conflict resolution behavior.

## Important APIs/data structures
- `UseCharCheck`, `IfFalseCheck`, and `RefactorCheck` derive from `ClangTidyCheck` and emit fix-its over controlled ranges.
- `StartsWithPotaCheck` and `EndsWithTatoCheck` specialize `RefactorCheck` to replace substrings in words such as `potato`.
- Tests use `ClangTidyError`, `FixItHint`, `Replacement`, and `runCheckOnCode` output to inspect replacement merging.

## Control flow
- Synthetic checks match AST nodes or token text and emit replacement edits.
- Test cases run one or more checks against source text and compare either transformed source or expected diagnostic/error behavior.
- Scenarios include non-overlapping edits, a replacement inside another replacement, two replacements inside one larger replacement, duplicate perfect overlaps, and incompatible overlaps.

## Dependencies
- Depends on clang-tidy core diagnostics/replacement application, AST matchers, the clang-tidy test harness, and GoogleTest.
- Uses synthetic code only; no external headers are required.

## Integration points
- Exercises the shared replacement combiner used when multiple clang-tidy diagnostics apply fixes to the same file.
- Provides regression coverage for checks that emit broad replacements while other checks emit smaller local edits.

## Risks
- Overlap resolution is central to safe automatic fixes; accepting conflicting edits can corrupt code, while over-rejecting can drop valid fixes.
- Exact source ranges from AST nodes and lexer tokens are fragile when test snippets change.
- Perfect-overlap behavior must distinguish identical fixes from incompatible same-range fixes.

## Test/build signals
- Build signal: unit target links clang-tidy diagnostic and replacement support.
- Runtime signal: expected transformed text and conflict diagnostics match for all overlapping replacement cases.
