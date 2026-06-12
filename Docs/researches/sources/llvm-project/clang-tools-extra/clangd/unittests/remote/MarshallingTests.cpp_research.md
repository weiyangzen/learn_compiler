# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/remote/MarshallingTests.cpp

## Purpose
This GoogleTest file validates clangd remote-index protobuf marshalling. It checks that symbols, references, relations, and request objects round-trip between clangd in-memory types and generated protobuf messages while translating paths between remote index roots and local client roots.

## Important APIs/data structures
Important types include `remote::Marshaller`, protobuf messages from `Index.pb.h`, `clangd::Symbol`, `Ref`, `RelationKind`, `LookupRequest`, `FuzzyFindRequest`, `RefsRequest`, `RelationsRequest`, `SymbolID`, `SymbolLocation`, `HeaderWithReferences`, and `llvm::UniqueStringSaver`. Helper functions `testPathURI` and `createSymbol` build stable fixture data.

## Control flow
Each test creates a marshaller with remote/local roots, serializes a clangd object with `toProtobuf`, deserializes with `fromProtobuf`, and compares YAML forms, IDs, limits, filters, or translated paths. Negative cases mutate protobuf fields or input URIs to assert that invalid absolute paths, empty paths, invalid symbol IDs, non-file URI schemes, and wrong roots return errors.

## Dependencies
The file depends on clangd index data structures, remote marshalling code, test filesystem helpers, LLVM URI/path/error/string utilities, generated protobuf classes, and gtest/gmock.

## Integration points
It protects the wire contract used by remote index servers and clients. URI translation tests ensure remote machine paths are transmitted as relative paths and reconstructed under the local index root. Request serialization tests cover lookup, fuzzy find, refs, and relations RPC payloads.

## Risks
Path handling is the major risk: accepting absolute paths or invalid URI schemes would leak machine-local paths or produce unusable client locations. Changes to symbol YAML serialization, origin rewriting, include-header validation, or protobuf enum mappings can break remote-index compatibility.

## Test/build signals
The tests run in the clangd unit-test suite. Passing signals that remote marshalling preserves expected fields, rejects malformed payloads, and keeps transmitted paths relative and slash-normalized.
