# Research: sources/llvm-project/clang-tools-extra/clang-doc/BitcodeReader.cpp

## Purpose

`BitcodeReader.cpp` deserializes clang-doc's internal bitcode format into transient `Info` objects. It validates the stream header/version, decodes records, routes nested blocks, rebuilds documentation/comment/type/reference relationships, and returns top-level infos.

## Important APIs/data structures

- `ClangDocBitcodeReader::readBitcode()` is the entry point.
- `validateStream()`, `readBlockInfoBlock()`, `skipUntilRecordOrBlock()`, and `readBlockToInfo()` control stream traversal.
- Template helpers `parseBlock()`, `readBlock()`, `readBlockWithNamespace()`, `readSubBlock()`, `handleSubBlock()`, and `routeReferenceBlock()` implement reusable nested-block parsing.
- `decodeRecord()` overloads parse strings, `SymbolID`, booleans, access specifiers, tag kinds, info kinds, field IDs, and locations.
- `parseRecord()` overloads map `RecordId`s into `NamespaceInfo`, `RecordInfo`, `FunctionInfo`, comments, templates, concepts, variables, friends, and references.
- `addTypeInfo()`, `addReference()`, `addChild()`, `addTemplate()`, and related specializations define legal parent-child relationships.

## Control flow

The reader checks the `DOCS` signature, then repeatedly reads top-level subblocks. Version and block-info blocks update validation metadata; top-level info blocks allocate transient `Info` subclasses and parse their contents. Each block parser loops until block end, dispatching records to `parseRecord()` and subblocks either to local accumulation vectors or generic relationship handlers. On block end, local vectors are copied into arena-backed arrays or lists.

## Dependencies

The file depends on `BitcodeReader.h`, bitcode constants and IDs from `BitcodeWriter.h`, representation types, LLVM bitstream cursor APIs, LLVM error handling, raw streams, time profiling, and the transient allocation helpers from the representation layer.

## Integration points

It consumes bitcode emitted by `ClangDocBitcodeWriter` and by `serialize::serialize()` during the mapper phase. Downstream reduction/generation code receives the returned `Info *` vector and expects namespace, child, type, template, comment, and reference fields to be reconstructed exactly.

## Risks

Reader and writer IDs must stay synchronized. Invalid field IDs, unsupported parent-child relationships, top-level nested-only blocks, malformed symbol IDs, wrong versions, and premature stream ends all produce errors. Some invalid paths still use `llvm_unreachable` or `ExitOnError`, so malformed input can be fatal in assertions or error-exit paths.

## Test/build signals

Signals include round-trip tests from `Info` to bitcode and back, version-mismatch failures, malformed stream diagnostics, coverage for all current `InfoType`s, comments, templates, concepts, variables, friends, references with `FieldId`, and successful parsing of mapper-produced bitcode during clang-doc integration tests.
