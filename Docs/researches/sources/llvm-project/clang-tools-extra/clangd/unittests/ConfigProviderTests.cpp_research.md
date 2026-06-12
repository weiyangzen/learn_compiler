# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/ConfigProviderTests.cpp

## Purpose

This file tests configuration providers: provider composition, YAML-file providers, ancestor-relative config discovery, caching, invalidation, diagnostics, and source-directory semantics.

## Important APIs and Data Structures

- `Provider` is the polymorphic config source under test.
- `FakeProvider` implements `getFragments()` and emits both diagnostics and a compiled fragment that appends a compile flag.
- `Provider::combine()`, `Provider::fromYAMLFile()`, and `Provider::fromAncestorRelativeYAMLFiles()` are the main factory APIs.
- `CapturedDiags`, `MockFS`, and `Params` capture diagnostics, simulate config files, and provide file paths for lookup.

## Control Flow

The combine test invokes two fake providers twice and verifies ordering plus lack of caching. YAML-file tests mutate the in-memory file across calls and check that unchanged content is cached, changed content is reparsed, and missing files are silent. Ancestor-relative tests choose config files based on `Params.Path` and apply parent configs before deeper configs. Source-info tests verify whether path conditions are interpreted as absolute or relative depending on provider type.

## Dependencies

The file depends on `Config.h`, `ConfigProvider.h`, `ConfigTesting.h`, `TestFS.h`, LLVM path/source-manager support, atomics, chrono, and gtest/gmock.

## Integration Points

Config providers are the layer between filesystem config files and clangd's runtime `Config`. They feed all config consumers, including compile flags, diagnostics, completion, indexing, and style behavior.

## Risks

Caching must suppress repeated diagnostics for unchanged files but invalidate when content changes or files disappear. Ancestor ordering affects override behavior. Relative path matching depends on source directory metadata and can silently change semantics if provider source info is wrong. Diagnostic file reporting includes notes and must avoid duplicate filenames.

## Test and Build Signals

Passing tests show clangd can discover, cache, combine, and apply config files predictably. Failures point to stale config, repeated diagnostics, wrong ancestor ordering, or incorrect path condition interpretation.
