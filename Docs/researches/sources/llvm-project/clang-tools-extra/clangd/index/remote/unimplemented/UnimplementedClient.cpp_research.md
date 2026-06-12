# Research: sources/llvm-project/clang-tools-extra/clangd/index/remote/unimplemented/UnimplementedClient.cpp

## Purpose
This file provides the remote client factory implementation used when clangd is built without remote index support.

## Important APIs/Data Structures
It implements `remote::getClient(llvm::StringRef Address, llvm::StringRef IndexRoot)` and returns `std::unique_ptr<clangd::SymbolIndex>`.

## Control Flow
The function ignores the address and root parameters, logs `Can't create SymbolIndex client without Remote Index support.`, and returns `nullptr`.

## Dependencies
It depends on `index/remote/Client.h`, clangd logging, and LLVM `StringRef`.

## Integration Points
The fallback is linked as `clangdRemoteIndex` by `remote/unimplemented/CMakeLists.txt`. Code that supports optional remote indexes can compile unchanged and detect unavailability at runtime.

## Risks
Callers that do not check for `nullptr` after `getClient` will fail later. The diagnostic is emitted for every attempted remote connection, so repeated retries can produce noisy logs.

## Test/Build Signals
Remote-disabled builds should compile this file and link `clangdRemoteIndex`. A minimal runtime test should call `getClient` and assert it returns null.
