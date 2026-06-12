# Research: sources/llvm-project/clang-tools-extra/clang-doc/Generators.cpp

## Purpose

`Generators.cpp` implements shared generator registry utilities and common Mustache-based generation orchestration for clang-doc output formats.

## Important APIs/data structures

- `LLVM_INSTANTIATE_REGISTRY(clang::doc::GeneratorRegistry)` defines the generator registry.
- `findGeneratorByName()` locates and instantiates a registered generator by format string.
- `getTagType()` maps `TagTypeKind` to display text.
- `createFileOpenError()` wraps filesystem errors.
- `MustacheGenerator::setupTemplate()` loads a template and registers partial templates.
- `MustacheGenerator::generateDocumentation()` generates intermediate JSON, clones the JSON directory tree into a docs-format directory, parses JSON files, and renders each through `generateDocForJSON()`.
- `getInfoTypeStr()` distinguishes info JSON, `index`, and `all_files`.
- `getRelativePathToRoot()` computes resource-relative paths.
- `Generator::addInfoToIndex()` inserts infos into the hierarchical index.

## Control flow

Mustache-based generators first load their templates, then invoke the JSON generator into `<root>/json`. They create the final docs directory, iterate JSON files recursively, mirror subdirectories, parse each JSON file, choose the object type, compute relative root paths, and call the derived renderer. The file also anchors generator object files so registry entries are linked.

## Dependencies

The file depends on `Generators.h`, clang-doc support file helpers, LLVM registry, JSON, Mustache, filesystem/path APIs, and time profiling.

## Integration points

HTML and Mustache Markdown generators inherit this orchestration. All generator lookup by the clang-doc tool goes through `GeneratorRegistry` and `findGeneratorByName()`. The index-building helper is shared by output generators and context construction.

## Risks

Mustache generation depends on JSON output existing and being parseable. Directory iteration errors, missing templates/partials, and path-prefix replacement issues can fail generation. Registry anchors are important; without them, linked generators may not self-register.

## Test/build signals

Signals include successful discovery of every generator format, correct error messages for unknown formats and missing templates, rendered HTML/Markdown from JSON intermediates, valid relative resource paths, and stable index hierarchy output.
