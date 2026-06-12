# Research: sources/llvm-project/clang-tools-extra/clang-doc/BitcodeWriter.cpp

## Purpose

`BitcodeWriter.cpp` serializes clang-doc `Info` structures into LLVM bitcode. It defines block and record name metadata, abbreviation layouts, header/version emission, per-record encoders, and per-`Info` block emission.

## Important APIs/data structures

- `BlockIdNameMap`, `RecordIdNameMap`, and `RecordsByBlock` bind enum IDs to names, abbreviations, and per-block record lists.
- Abbreviation helpers define encodings for bools, integers, symbol IDs, strings, and locations.
- `ClangDocBitcodeWriter::emitHeader()`, `emitBlockInfoBlock()`, and `emitVersionBlock()` write stream metadata.
- `emitRecord()` overloads serialize `SymbolID`, strings, locations, booleans, integers, and unsigned values.
- `emitBlock()` overloads serialize references, friends, types, typedefs, comments, namespaces, enums, records, bases, functions, concepts, templates, constraints, and variables.
- `dispatchInfoForWrite()` selects the right block encoder based on `InfoType`.

## Control flow

The writer constructor emits the signature, block-info records, and version block. `dispatchInfoForWrite()` receives an `Info *`, switches on its type, and enters the appropriate subblock. Each block writes scalar records and recursively emits child blocks, using `FieldId` to label references as namespace, parent, virtual parent, type, concept, friend, or child references.

## Dependencies

The file depends on `BitcodeWriter.h`, `Representation.h`, LLVM bitstream writer APIs, indexed maps, diagnostics, bitcode abbreviation classes, and representation helpers such as comment-kind conversion.

## Integration points

The mapper serializes emitted `Info` objects through this writer before reporting key-value results. `BitcodeReader.cpp` relies on the same IDs, record layouts, version, and field markers to reconstruct infos.

## Risks

Adding a block or record requires updating the enum, name map, and `RecordsByBlock`; missing one breaks block info or parsing. `prepRecordData()` omits false/zero/empty fields, so defaults must remain meaningful. The writer asserts size limits for strings, symbol IDs, and record IDs; oversized data can trip assertions. Reader/writer drift is the main compatibility risk.

## Test/build signals

Signals include bitcode round-trip tests, stable version handling, block-info validity, coverage for all `InfoType` cases in `dispatchInfoForWrite()`, and serialization tests for comments, templates, concepts, variables, friends, references, and nested children.
