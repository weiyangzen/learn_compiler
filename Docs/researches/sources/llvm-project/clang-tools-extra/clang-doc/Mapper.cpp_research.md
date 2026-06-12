# Research: sources/llvm-project/clang-tools-extra/clang-doc/Mapper.cpp

## Purpose

`Mapper.cpp` implements clang-doc's AST visitor and consumer. It visits declarations, serializes documentation `Info` objects, and reports bitcode payloads into the tooling execution context keyed by declaration USR.

## Important APIs/data structures

- `MapASTVisitor` methods implement `HandleTranslationUnit()` and visitor callbacks for namespaces, records, enums, methods, functions, typedefs, aliases, concepts, and variables.
- `mapDecl()` is the central template that filters declarations, generates USRs, deduplicates definitions, emits infos through `serialize::Serializer`, and reports serialized bitcode.
- Static `USRVisited` and `USRVisitedGuard` prevent duplicate definition emission across visits.
- `isTypedefAnonRecord()` allows typedef-anonymous records to bypass normal duplicate suppression.
- `getComment()`, `getDeclLocation()`, `getLine()`, and `getFile()` collect source/comment metadata.

## Control flow

When Clang finishes parsing a translation unit, `HandleTranslationUnit()` optionally starts time tracing, traverses the translation unit declaration, resets transient storage, and finishes tracing. Each visitor calls `mapDecl()` with an appropriate definition flag. `mapDecl()` skips system headers and function-local declarations, creates a USR, checks duplicate state under a mutex, computes file/location/comment data, asks the serializer for child/parent infos, and reports each serialized result to `CDCtx.ECtx`.

## Dependencies

The file depends on `Mapper.h`, `Serialize.h`, Clang comments, Unified Symbol Resolution generation, LLVM string utilities, string sets, mutexes, time profiling, and representation transient storage.

## Integration points

`ClangDoc.cpp` creates `MapASTVisitor` as the AST consumer for clang-doc frontend actions. The reported bitcode is later reduced/read by clang-doc's serialization pipeline and rendered by generators.

## Risks

Deduplication is global static state protected by a mutex, so multi-run process reuse and parallel translation units need careful behavior. Skipping system headers and function-local declarations defines the documentation boundary. `getFile()` strips `SourceRoot` prefixes and sets `IsFileInRootDir`; incorrect roots affect repository links and paths. Transient arena reset must occur after all mapper serialization for the translation unit.

## Test/build signals

Signals include mapper tests for each supported declaration kind, no duplicate output for repeated declarations, correct handling of definitions versus declarations, anonymous typedef records, public-only filtering via serializer, source-root-relative files, comments, and successful execution-context key/value reporting.
