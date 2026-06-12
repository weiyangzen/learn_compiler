# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/HeadersTests.cpp

## Purpose

This file tests clangd include collection and include insertion behavior. It verifies `IncludeStructure` collection from preprocessing, include graph/depth tracking, main-file inclusion caching, search path canonicalization, duplicate suppression, preferred/verbatim header handling, include directive spelling, presumed-location handling, and `IncludeInserter` behavior with and without Clang header search information.

## Important APIs/data structures

- `HeadersTest` is the main fixture. It owns `MockFS`, `MockCompilationDatabase`, path fields, quote/angle include filters, and a `CompilerInstance`.
- `setupClang()` builds a compiler invocation from `ParseInputs`, creates a VFS from the mock filesystem, and prepares a compiler instance for preprocessing.
- `collectIncludes()` runs a `PreprocessOnlyAction`, calls `IncludeStructure::collect()`, and returns the populated include data.
- `calculate()` constructs an `IncludeInserter`, registers existing inclusions, checks `shouldInsertInclude()`, and returns `calculateIncludePath()` output.
- `insert()` calls `IncludeInserter::insert()` and returns the produced `TextEdit`.
- Matchers `written`, `resolved`, `includeLine`, `directive`, and `Distance` make assertions over `Inclusion` records and include-depth graph entries.

## Control flow

Collection tests populate `MockFS`, run preprocessing, and inspect `IncludeStructure::MainFileIncludes`, `IncludeChildren`, `SearchPathsCanonical`, `mainFileIncludesWithSpelling()`, and `includeDepth()`. They cover resolved and unresolved includes, transitive include graph edges, preamble replay without duplicate include records, include directive token kinds (`#include`, `#import`, `#include_next`), and canonical search path collection.

Insertion tests call `calculate()` with real, preferred, and verbatim headers under different search path and filter configurations. They assert quoted versus angled spelling, search-path shortening, full-path filter matching, off-include-path rejection, same-file rejection, preferred header substitution, duplicate suppression by written spelling or resolved path, and directive-specific insertion text for `#include` and `#import`.

The standalone `NoHeaderSearchInfo` case validates fallback behavior when `HeaderSearchInfo` is null. `PresumedLocations` checks that line-map inclusions from a built-in `-include` file can be attributed to the main file, while ordinary included files with similar `#line` content do not affect main-file include collection.

## Dependencies

The file includes `Headers.h`, `Compiler.h`, `Matchers.h`, `TestFS.h`, `TestTU.h`, Clang token/frontend/action headers, Clang `HeaderIncludes`, LLVM string/error/format/path utilities, LLVM error test helpers, gtest/gmock, and `<optional>`. It relies on Clang preprocessing and header search state rather than only pure string helpers.

## Integration points

`IncludeStructure` feeds clangd features such as diagnostics, include cleanup, dependency tracking, and preamble-aware document state. `IncludeInserter` is used by code actions and completion/import insertion paths to choose the shortest valid include spelling and avoid duplicates. The tests connect mock compilation database flags, VFS-backed files, Clang header search, and text edits.

## Risks

Include behavior is sensitive to search path order, canonicalization, platform path spelling, and Clang preprocessing semantics. Duplicate detection must consider both written and resolved headers, which can diverge for unresolved or preferred includes. Presumed-location behavior is subtle and can accidentally attribute generated or built-in includes to the wrong file. Running real preprocessing makes tests more realistic but also couples them to compiler invocation setup.

## Test/build signals

Passing signals include exact `Inclusion` fields, include graph/depth entries, search path order, calculated include spellings, duplicate-suppression empty results, generated `TextEdit` strings, and correct treatment of presumed locations. The fixture requires successful compiler invocation and `PreprocessOnlyAction::BeginSourceFile()` setup for most cases.
