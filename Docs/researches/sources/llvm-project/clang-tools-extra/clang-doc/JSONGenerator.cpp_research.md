# Research: sources/llvm-project/clang-tools-extra/clang-doc/JSONGenerator.cpp

## Purpose

`JSONGenerator.cpp` implements clang-doc's JSON output generator. It serializes selected clang-doc `Info` structures, comments, references, contexts, indexes, and Markdown-support metadata into formatted JSON files.

## Important APIs/data structures

- `JSONGenerator` derives from `Generator` and registers format `"json"`.
- Serialization helpers cover locations, comments, descriptions, common info attributes, references, Markdown references, common children, templates, constraints, concepts, types, fields, functions, enum values, enums, typedefs, base records, friends, records, variables, and namespaces.
- `ContextsMap` stores navigation context chains for records and namespaces.
- `determineFileName()` chooses JSON filenames: mangled record names, namespace `index`, or info names.
- `serializeAllFiles()` and `serializeIndex()` write top-level index JSON files.
- `generateDocumentation()` creates output directories, groups infos by file path, sets documentation filenames, optionally enables Markdown mode, writes JSON files, and serializes the index.

## Control flow

The generator walks the input `StringMap<Info *>`, creates a `<root>/json` directory structure from each info's relative path, selects filenames, and records one info per output path. For each output file, it builds context chains when needed, calls `generateDocForInfo()`, and emits pretty JSON. Namespace and record infos are fully serialized; concept, enum, function, typedef, variable, and friend top-level cases currently fall through without full top-level object serialization, though they are serialized as children of scopes.

## Dependencies

The file depends on `Generators.h`, representation types, Clang specifier spelling, LLVM JSON, arrays, path/filesystem support, string maps/sets, and formatting helpers.

## Integration points

Mustache-based HTML and Markdown generators invoke this generator first to produce their intermediate JSON. The generated index and all-files JSON are consumed by templates and downstream tools. It relies on `ClangDocContext` for repository URLs, project name, output format, and index data.

## Risks

Output shape drives templates, so key names and `Has*` booleans are compatibility-sensitive. Markdown mode mutates reference path behavior and writes `all_files.json`. Context serialization depends on parent USR lookup in the filtered info map; missing parents truncate navigation. File grouping skips duplicate paths, so filename collisions can drop later infos.

## Test/build signals

Signals include valid JSON for namespaces and records, expected child serialization for functions/enums/typedefs/concepts/variables/friends, correct repository line URLs, comments classified into description buckets, context breadcrumbs, Markdown reference paths, index/all-files output, and collision/empty-index behavior.
