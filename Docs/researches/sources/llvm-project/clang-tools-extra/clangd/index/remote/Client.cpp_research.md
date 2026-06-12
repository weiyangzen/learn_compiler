# Research: sources/llvm-project/clang-tools-extra/clangd/index/remote/Client.cpp

## Purpose
This file implements the real gRPC remote index client. It adapts clangd's synchronous `SymbolIndex` interface to streaming RPCs served by `clangd-index-server`.

## Important APIs/Data Structures
`IndexClient` subclasses `clangd::SymbolIndex`. It owns a generated `remote::v1::SymbolIndex::Stub`, a gRPC channel, server address, atomic connection status, `Marshaller`, and request deadline. `streamRPC` is the core template that sends a protobuf request, reads stream and final messages, unmarshals responses, invokes callbacks, logs counts, and returns `has_more`.

## Control Flow
Each `SymbolIndex` method converts native requests using `Marshaller::toProtobuf`, calls the matching stub streaming method, reads result messages until the stream ends, and returns or ignores the final `has_more` according to the `SymbolIndex` method contract. `getClient` creates an insecure channel and returns an `IndexClient`.

## Dependencies
The file depends on gRPC C++ headers, generated `Service.grpc.pb.h`, remote feature/version helpers, `Marshalling.h`, clangd `Index.h`, logging, tracing, LLVM error/string utilities, atomics, and chrono.

## Integration Points
`remote::getClient` is the factory used by `dexp remote:<addr>` and other remote index consumers. The client and server share the protobuf service contract and marshalling path normalization rules.

## Risks
The channel uses insecure credentials. `streamRPC` initializes `HasMore` to true so transport failures can conservatively report more data. `lookup`, `relations`, and `reverseRelations` discard the boolean returned by `streamRPC`, matching void API shape but hiding truncation/failure hints. Deadlines are fixed at one second by default.

## Test/Build Signals
Tests or smoke checks should verify connection state logging, deadlines, metadata headers, successful stream parsing, malformed response handling, final `has_more`, and path translation through a real or fake gRPC server.
