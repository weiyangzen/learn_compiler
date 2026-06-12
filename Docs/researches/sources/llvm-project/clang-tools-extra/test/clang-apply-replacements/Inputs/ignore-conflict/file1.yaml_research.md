# Research: sources/llvm-project/clang-tools-extra/test/clang-apply-replacements/Inputs/ignore-conflict/file1.yaml

## Purpose
Provides a .yaml serialized clang tooling replacement fixture with 2 replacement record(s). Diagnostic names: test-ignore-conflict-insertion, test-ignore-conflict-insertion.

## Important APIs/Data Structures
YAML/YML fields include `MainSourceFile`, optional `BuildDirectory`, `Diagnostics`, `DiagnosticMessage`, `FilePath`, `FileOffset`, and `Replacements` with offset/length/text triples.

## Control Flow
The paired lit test substitutes `$(path)`, clang-apply-replacements reads this change-description file, groups replacements by target file, and applies or rejects them. Representative offsets: 0, 0, 0, 0.

## Dependencies
Depends on the target fixture file in the same Inputs scenario and on path substitution from the driver test.

## Integration Points
Serves as serialized output from a clang-tidy/clang tooling diagnostic for clang-apply-replacements regression tests.

## Risks
Offsets are byte offsets into exact fixture text; changing whitespace, comments, or line endings can invalidate the replacement set. Conflicting fixtures intentionally must remain conflicting.

## Test/Build Signals
Pass signal is the paired driver test producing expected transformed source, expected conflict diagnostics, or expected preservation/removal of this change-description file.
