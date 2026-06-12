# Research: sources/llvm-project/clang-tools-extra/clangd/index/remote/server/Server.cpp

## Purpose
This file implements the gRPC remote index server. It loads a local clangd index as Dex, serves streaming `SymbolIndex` RPCs, exposes monitoring data, supports index hot reload, logging, tracing, graceful shutdown, and optional memory trimming.

## Important APIs/Data Structures
Command-line options include index path, project root, log level, public logging, trace file, server address, idle timeout, and result limit. `RemoteIndexServer` implements `v1::SymbolIndex::Service`. Its methods include `Lookup`, `FuzzyFind`, `Refs`, `ContainedRefs`, `Relations`, and `ReverseRelations`. `Monitor` implements `v1::Monitor::Service`. Helpers include `hotReload`, `runServerAndWait`, `maybeTrimMemory`, and `makeLogger`.

## Control Flow
`main` validates an absolute index root, sets logging/tracing, loads the index with Dex and contained-ref support, wraps it in `SwapIndex`, starts a hot-reload thread polling file status every 30 seconds, then runs gRPC services until shutdown. Each RPC logs and traces the request, unmarshals protobuf through `Marshaller`, applies result limits where possible, calls the underlying `SymbolIndex`, marshals stream results, sends a final `has_more` message, and logs summary timing.

## Dependencies
The file depends on generated service/monitoring protobufs, `Marshalling`, clangd index serialization, `SwapIndex`, logging, tracing, shutdown, VFS, gRPC, health checks, optional reflection, and optional glibc `malloc_trim`.

## Integration Points
It is the server counterpart to `remote/Client.cpp` and `remote/monitor/Monitor.cpp`. It serves indexes produced by `clangd-indexer`/serialization and loaded through `loadIndex`.

## Risks
RPC credentials are insecure. `Relations` and `ReverseRelations` final messages always set `has_more(true)`, which may mislead clients. Hot reload compares only modification time and size, and index-age monitoring uses artifact mtime rather than source commit time. Public logging redacts request-scoped details but still depends on format-string discipline.

## Test/Build Signals
Smoke tests should cover startup validation, local index loading, every RPC, result limiting, malformed protobuf requests, hot reload success/failure, monitor output, logging modes, tracing file creation, and shutdown behavior.
