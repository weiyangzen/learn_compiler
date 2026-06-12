# Research: sources/llvm-project/clang-tools-extra/clang-apply-replacements/lib/Tooling/ApplyReplacements.cpp

## Purpose
This file implements collection, grouping, deduplication, conflict detection, application, and cleanup for Clang replacement YAML files.

## Important APIs/data structures
Key functions include `detail::collectReplacementsFromDirectory`, specializations for `TUReplacements` and `TUDiagnostics`, `groupReplacements`, `mergeAndDeduplicate`, `applyChanges`, and `deleteReplacementFiles`. It uses `tooling::Replacement`, `tooling::AtomicChange`, `FileEntryRef`, `SourceManager`, `yaml::Input`, and allowed extensions `.yaml`/`.yml`.

## Control flow
Collection recursively walks a directory, skips dot-prefixed directories, reads YAML files, deserializes into the requested TU type, and records successfully parsed files. Grouping canonicalizes paths, deduplicates diagnostics fixes across translation units, and sorts replacements per file. Merging builds one `AtomicChange` per file, reports conflicts, optionally tries shifted insert-conflict resolution, and stores resulting changes. Applying reads the target file and calls `tooling::applyAtomicChanges`; deletion removes replacement files.

## Dependencies
It depends on Clang basic/source/format/lexer/rewrite/tooling YAML APIs and LLVM filesystem, memory buffer, path, and output utilities.

## Integration points
This is the implementation library for `clang-apply-replacements` and also a reusable entry point for other tools needing replacement application.

## Risks
Diagnostics are currently printed to `errs()` rather than `DiagnosticsEngine`. Missing target files are warned once and ignored. Conflict recovery only handles a subset of insert conflicts.

## Test/build signals
Build success confirms template specializations and API linkage; runtime success is represented by `mergeAndDeduplicate` returning true and `applyChanges` returning changed file text.
