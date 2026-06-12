# Research: sources/llvm-project/flang-rt/lib/runtime/io-api-gpu.h

## Purpose
Declares GPU I/O support hooks shared between device-side stubs and the host-side RPC server.

## Important APIs/Data Structures
The visible API is `RegisterRPCHandlers()`. The header also includes integer types needed for opcode/interface definitions consumed by GPU/server implementation files.

## Control Flow
This header has no executable logic. Host code calls `RegisterRPCHandlers` to install callbacks that handle I/O RPC requests emitted by device code.

## Dependencies
Depends only on `<cstdint>` and the `Fortran::runtime::io` namespace. RPC implementation details live in the `.cpp` files.

## Integration Points
Included by `io-api-gpu.cpp` and `io-api-server.cpp`. It forms the small coordination point between device stubs and server registration.

## Risks
The declaration must stay synchronized with server implementation and offload runtime expectations. Adding GPU I/O operations requires coordinated opcode and callback changes outside this header.

## Test/Build Signals
Build success in offload configurations is the main signal. Runtime tests should ensure host callback registration occurs before device I/O RPCs are issued.
