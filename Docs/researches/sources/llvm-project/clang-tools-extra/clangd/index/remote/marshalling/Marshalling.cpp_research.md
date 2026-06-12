# Research: sources/llvm-project/clang-tools-extra/clangd/index/remote/marshalling/Marshalling.cpp

## Purpose
This file implements conversion between clangd native index/request types and remote protobuf messages, including translation between local/remote filesystem roots and wire-format relative paths.

## Important APIs/Data Structures
`Marshaller` implements `fromProtobuf` for requests, symbols, refs, contained refs, and relation result pairs, plus `toProtobuf` for the corresponding native types. Helpers include `getIDs`, `relativePathToURI`, `uriToRelativePath`, `fromProtobuf`/`toProtobuf` for positions, symbol info, symbol locations, and include headers. It stores `RemoteIndexRoot`, `LocalIndexRoot`, an arena, and a `UniqueStringSaver` for stable strings.

## Control Flow
The constructor normalizes absolute roots to slash-separated paths with trailing separators. Client-side request serialization strips `LocalIndexRoot` from proximity paths and sends relative POSIX paths. Server-side request deserialization prepends `RemoteIndexRoot`. Server-side response serialization converts file URIs and non-literal include headers into relative paths. Client-side response deserialization converts those paths back into local file URIs and saves strings in the arena.

## Dependencies
The implementation depends on generated `Index.pb.h`, clangd `Index`, `Ref`, `Serialization`, `Symbol`, `SymbolID`, `SymbolLocation`, `Headers`, `Protocol`, `URI`, logging, LLVM path utilities, and error handling.

## Integration Points
Both `Client.cpp` and `Server.cpp` use this class for all remote index RPC payloads. Its path policy defines the server/client root contract documented in `Marshalling.h`.

## Risks
There is a likely field-mapping bug: `Marshaller::fromProtobuf(const FuzzyFindRequest*)` appends `preferred_types()` into `Result.ProximityPaths` instead of `Result.PreferredTypes`. URI conversion rejects non-file schemes for index locations. `uriToRelativePath` requires paths to start with `RemoteIndexRoot`, so mismatched index roots can drop otherwise valid symbols/refs.

## Test/Build Signals
Tests should round-trip every request/result type, cover Windows and POSIX path normalization, literal vs URI include headers, invalid IDs, empty/absolute relative paths, non-file URIs, and the preferred-types deserialization path.
