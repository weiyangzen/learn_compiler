# Research: sources/llvm-project/clang-tools-extra/clang-apply-replacements/tool/ClangApplyReplacementsMain.cpp

## Purpose
This source implements the `clang-apply-replacements` command-line tool, which reads YAML change descriptions, merges them, applies them to source files, optionally formats touched code, and optionally deletes change-description files.

## Important APIs/data structures
Important options include positional `Directory`, `-remove-change-desc-files`, `-ignore-insert-conflict`, `-format`, `-style-config`, and `-style`. It uses `ScopedFileRemover`, `DiagnosticsEngine`, `TUReplacements`, `TUDiagnostics`, `FileToChangesMap`, `tooling::ApplyChangesSpec`, and APIs from `ApplyReplacements.h`.

## Control flow
`main` parses visible option categories, creates diagnostics, resolves format style, collects replacement YAML and diagnostic YAML from the directory, optionally creates a scoped remover, builds a `SourceManager`, merges and deduplicates changes, creates an apply spec, applies changes per file, and writes new file contents to disk.

## Dependencies
It depends on the clangApplyReplacements library, Clang format/basic/rewrite/tooling APIs, LLVM command-line support, and filesystem writing.

## Integration points
The tool is a batch applicator for clang-tidy and other Clang tooling replacement outputs.

## Risks
`TUFiles` is cleared between collecting replacements and diagnostics, so removal tracks the second collection's files. File write failures are reported but do not change the final zero return once merging succeeds.

## Test/build signals
A nonzero exit occurs on bad style, directory iteration error, or merge conflict. Successful application rewrites target files in place.
