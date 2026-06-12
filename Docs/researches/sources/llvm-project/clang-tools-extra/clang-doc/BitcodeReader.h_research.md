# Research: sources/llvm-project/clang-tools-extra/clang-doc/BitcodeReader.h

## Purpose

`BitcodeReader.h` declares `ClangDocBitcodeReader`, the class responsible for converting an LLVM bitstream into clang-doc `Info` objects.

## Important APIs/data structures

- `ClangDocBitcodeReader(llvm::BitstreamCursor &, DiagnosticsEngine &)` stores the input stream and diagnostics engine.
- `llvm::Expected<std::vector<Info *>> readBitcode()` is the public entry point.
- Private enum `Cursor` describes scanner states: bad block, record, block end, and block begin.
- `ReferenceMap` maps a `FieldId` to a vector of references for specialized routing.
- Private methods cover validation, version/block-info parsing, generic block parsing, subblock matching, reference routing, record reading, info allocation, cursor scanning, and subblock handling.
- State includes the bitstream cursor, optional block-info metadata, current reference field, and diagnostics.

## Control flow

The class exposes one high-level parse call. Internally, the implementation validates the signature, reads metadata blocks, creates concrete `Info` subclasses for top-level blocks, and recursively parses nested records/subblocks using template helpers declared here.

## Dependencies

The header depends on `BitcodeWriter.h` for block/record constants, `Representation.h` for output data structures, LLVM bitstream reader APIs, LLVM `Expected/Error`, diagnostics, and `<optional>`.

## Integration points

This reader is the counterpart to `ClangDocBitcodeWriter`. It is used by clang-doc reduction/generation flows that need to turn mapper-emitted bitcode values back into structured documentation information.

## Risks

Because many helpers are templates, relationship rules live in the implementation and compile-time declarations must remain consistent with the supported `Info` graph. `CurrentReferenceField` is mutable parser state, so reference block parsing must update and consume it in the correct order.

## Test/build signals

Build signals include template declarations matching their definitions in `BitcodeReader.cpp`. Test signals include successful bitcode round trips, graceful `Expected` errors on invalid streams, and complete coverage of all declared block and record types.
