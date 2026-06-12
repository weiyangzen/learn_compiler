# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/StdLibTests.cpp

## Purpose

This file tests clangd's standard-library indexing support. It verifies umbrella-header generation for C versus C++, indexing of a discovered standard-library location, deduplication/versioning in `StdLibSet`, end-to-end code completion from the stdlib index, and preservation of documentation comments for symbols found only through the stdlib index.

## Important APIs/Data Structures

- `getStdlibUmbrellaHeader(LangOptions)` generates source that includes standard library headers appropriate for the language mode.
- `indexStandardLibrary(HeaderSource, CompilerInvocation, StdLibLocation, FS)` builds a symbol slab from a standard-library include root.
- `StdLibSet::add(LangOptions, HeaderSearch)` decides whether a standard-library location/language mode should be indexed.
- `StdLibLocation` records discovered standard-library include paths.
- `ClangdServer`, `CodeCompleteOptions`, `runCodeComplete`, and `runCustomAction` exercise server-level completion and direct index queries.
- Matchers `Named` and `StdlibSymbol` validate indexed symbols and completion items.

## Control Flow

`getStdlibUmbrellaHeader` checks that C++ mode includes headers such as `<string>` and `<cstdio>` but omits C-only headers such as `<ios646.h>`, while C mode includes C headers such as `<stdio.h>` and omits C++ headers.

`indexStandardLibrary` constructs a mock filesystem with a C++ standard header whose declarations depend on `__cplusplus`, builds a compiler invocation with `-std=c++14` and system include paths, and verifies that only the C++14 symbol is indexed from the configured stdlib path.

`StdLibSet` manipulates config and mock header search paths to verify disabled indexing, required sentinel headers (`vector` for C++, `stdio.h` for C), deduplication for the same language mode/path, and reindexing for a new language mode.

The end-to-end tests enable `Config::Index.StandardLibrary`, start a `ClangdServer` with a mock stdlib include path, wait for idle indexing, then verify completion results and documentation comments from the stdlib index.

## Dependencies

The file depends on clangd server, code completion, compiler invocation, config, sync API, test filesystem, index interfaces, and `index/StdLib.h`. It also uses Clang `LangOptions`, `SourceManager`, header-search machinery, LLVM error helpers, and gtest/gmock.

## Integration Points

The suite connects config-controlled stdlib indexing to compiler invocation construction, header search paths, mock filesystem content, dynamic symbol indexing, code completion, and custom server actions that query the active index. It guards the path from discovering a standard library to exposing its symbols in user-facing completion.

## Risks

- The stdlib discovery logic depends on sentinel headers and language options; changes to required headers or language-mode detection can affect indexing.
- End-to-end tests rely on asynchronous server indexing and `blockUntilIdleForTest`.
- Mock stdlib headers are intentionally small, so they verify integration mechanics rather than real standard-library completeness.
- Completion expectations require stdlib symbols to carry angle-bracket include headers.

## Test/Build Signals

Passing tests indicate that clangd can decide when to index the standard library, build an index with the correct language mode, avoid duplicate work, surface stdlib symbols in completion, and preserve documentation comments in the stdlib index. Failures usually point to config plumbing, header search discovery, compiler invocation setup, dynamic index integration, or completion/index metadata changes.
