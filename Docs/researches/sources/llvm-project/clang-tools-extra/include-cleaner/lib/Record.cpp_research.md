# Research: sources/llvm-project/clang-tools-extra/include-cleaner/lib/Record.cpp

## Purpose
Implements AST, preprocessor, and IWYU pragma recording used as input to include-cleaner analysis.

## Important APIs/data structures
Defines `PPRecorder`, `PragmaIncludes::RecordPragma`, `RecordedAST::record`, `RecordedPP::record`, and `PragmaIncludes` query methods.

## Control flow
`PPRecorder` tracks main-file active state, records main-file include directives and macro references. `RecordPragma` parses comments for keep/export/private pragmas, records self-contained/private/exporter/keep facts, deduces associated headers, and finalizes exporter maps. `RecordedAST` collects top-level main-file declarations while filtering implicit template specializations.

## Dependencies
Depends on public record/types headers, clang AST/preprocessor/header-analysis APIs, standard-library mapping, LLVM allocators/containers/path utilities, and file unique IDs.

## Integration points
The standalone tool installs these callbacks during frontend action execution, then passes recorded data to `analyze` and `writeHTMLReport`.

## Risks
PP callback state depends on main-file transitions. IWYU pragma stack handling is fragile around unmatched begin/end comments. File reopening for exporters may fail silently.

## Test/build signals
CLI and unit tests around include retention, exports, associated headers, macro references, and unused includes provide coverage.
