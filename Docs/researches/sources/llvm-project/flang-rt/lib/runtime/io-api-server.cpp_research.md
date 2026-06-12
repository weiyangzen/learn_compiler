# Research: sources/llvm-project/flang-rt/lib/runtime/io-api-server.cpp

## Purpose
Implements host-side RPC handling for GPU-originated Fortran I/O operations, currently focused on basic external output.

## Important APIs/Data Structures
Defines `IOContext`, `DeferredFunctionBase`, `DeferredFunction`, `DeferredContext`, `EnqueueDeferred`, `HandleOpcodesImpl`, `HandleRPCOpcodes`, and `RegisterRPCHandlers`. Deferred command objects store copied strings and arguments until the final `EndIoStatement`.

## Control Flow
RPC opcode handling creates a `DeferredContext` for begin statements, enqueues output and handler calls against the placeholder cookie, and on `EndIoStatement` replays commands in order against the real host runtime I/O API. Cookie arguments are rewritten to the current host cookie during replay, and the resulting `Iostat` is returned to the device caller.

## Dependencies
Uses runtime dynamic arrays/memory/terminator, public I/O APIs, `io-api-gpu.h`, and LLVM offload shared RPC/dispatch headers.

## Integration Points
Pairs with `io-api-gpu.cpp` device stubs and registers through `__tgt_register_rpc_callback` when available. The replayed functions are the normal `IONAME(...)` host I/O entry points.

## Risks
Deferred execution exists because nested/parallel GPU I/O conflicts with Fortran I/O restrictions. Memory ownership for copied strings and deferred objects must be exact. Unsupported descriptors/formats intentionally crash.

## Test/Build Signals
Tests should run GPU offload output for supported scalar types and verify ordering, handler behavior, and cleanup after `EndIoStatement`. Build should cover configurations with and without the target RPC registration symbol.
