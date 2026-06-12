# Research: sources/llvm-project/clang-tools-extra/clangd/index/remote/Client.h

## Purpose
This header declares the remote index client factory. It hides whether the build uses the real gRPC implementation or the unimplemented fallback.

## Important APIs/Data Structures
The only public API is `remote::getClient(llvm::StringRef Address, llvm::StringRef IndexRoot)`, returning `std::unique_ptr<clangd::SymbolIndex>`.

## Control Flow
Callers pass a server address and an absolute local project root. The implementation attempts to resolve/connect and returns a synchronous `SymbolIndex` wrapper, or `nullptr` if remote support or connection setup is unavailable.

## Dependencies
The header depends on `index/Index.h`, LLVM `StringRef`, and standard memory.

## Integration Points
`dexp` calls this for `remote:` index locations. The real implementation lives in `Client.cpp`; the remote-disabled implementation lives in `unimplemented/UnimplementedClient.cpp`. Both satisfy this declaration.

## Risks
The comment promises `nullptr` if the address is not resolved during the call, but the real `Client.cpp` currently constructs a channel and client without an explicit readiness check. Callers must still handle `nullptr` because remote-disabled builds return it.

## Test/Build Signals
Builds with and without `CLANGD_ENABLE_REMOTE` should both expose this symbol. Runtime tests should cover valid roots, empty roots, unreachable addresses, and fallback behavior.
