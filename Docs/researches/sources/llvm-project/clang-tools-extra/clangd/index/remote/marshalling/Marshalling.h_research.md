# Research: sources/llvm-project/clang-tools-extra/clangd/index/remote/marshalling/Marshalling.h

## Purpose
This header declares `remote::Marshaller`, the shared client/server translator between clangd's native index API and protobuf wire messages.

## Important APIs/Data Structures
Public conversions cover symbols, refs, contained refs, relation results, lookup/fuzzy-find/refs/contained-refs/relations requests, plus `relativePathToURI` and `uriToRelativePath`. Private helpers handle symbol locations, positions, symbol info, and include headers. The class owns normalized remote/local roots and string-lifetime storage.

## Control Flow
Server-side construction generally provides `RemoteIndexRoot` only and uses `toProtobuf` for index responses and `fromProtobuf` for incoming requests. Client-side construction generally provides `LocalIndexRoot` only and uses `toProtobuf` for outgoing requests and `fromProtobuf` for incoming responses. At least one root is required.

## Dependencies
The header includes generated `Index.pb.h`, clangd `Index.h`, LLVM `StringRef`, and `StringSaver`.

## Integration Points
It is the serialization boundary for `remote/Client.cpp` and `remote/server/Server.cpp`. Any protobuf schema or native `SymbolIndex` request change must be reflected here.

## Risks
The root normalization and string saver are essential for pointer fields such as `SymbolLocation::FileURI`; callers must keep the `Marshaller` alive while using returned native objects. The API uses overloaded names heavily, so schema additions can be easy to miss.

## Test/Build Signals
Compile signal comes from `clangdRemoteMarshalling`. Unit coverage should assert that each public conversion preserves native fields, handles errors with `llvm::Expected`, and enforces the relative-path contract.
