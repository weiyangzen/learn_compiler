# Research: sources/llvm-project/clang-tools-extra/include-cleaner/include/clang-include-cleaner/Record.h

## Purpose
Declares recording helpers that capture AST roots, preprocessor include/macro events, and IWYU pragma metadata during parsing.

## Important APIs/data structures
Defines `PragmaIncludes`, `RecordedAST`, and `RecordedPP`. Important methods include `PragmaIncludes::record`, `shouldKeep`, `getPublic`, `getExporters`, `isSelfContained`, `RecordedAST::record`, and `RecordedPP::record`.

## Control flow
Clients install returned AST consumers and PP callbacks during a clang parse, then pass recorded roots/includes/macro references/pragma facts to analysis.

## Dependencies
Depends on `Types.h`, clang AST/preprocessor/file manager declarations, LLVM dense containers, allocators, and file unique IDs.

## Integration points
Used by the standalone tool to connect clang frontend parsing to include-cleaner analysis; also designed so clangd can provide equivalent recorded data.

## Risks
Records are keyed by file unique IDs to survive multiple file managers, but exporter paths still require reopening through a file manager and are documented as fragile.

## Test/build signals
Regression tests around keep/export/private pragmas, include matching, and tool edits validate this API indirectly.
