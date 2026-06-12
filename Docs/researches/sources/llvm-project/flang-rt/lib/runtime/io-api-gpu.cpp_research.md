# Research: sources/llvm-project/flang-rt/lib/runtime/io-api-gpu.cpp

## Purpose
Implements GPU-side stubs for a subset of the Fortran I/O API, forwarding basic output operations to a host-side RPC server.

## Important APIs/Data Structures
Exports GPU variants of I/O entry points including begin external output, `EnableHandlers`, scalar output functions for integer/real/complex/ascii/character/logical values, and end statement support. It uses RPC opcode constants from `io-api-gpu.h`/shared RPC dispatch.

## Control Flow
Each GPU API function packages arguments and invokes an RPC call associated with the corresponding I/O opcode. The returned `Cookie` represents a deferred host-side context, and subsequent output calls pass that cookie back until `EndIoStatement`.

## Dependencies
Depends on `io-api-gpu.h`, public `io-api.h`, and LLVM offload shared RPC headers.

## Integration Points
Pairs with `io-api-server.cpp`, which registers host callbacks and executes deferred real runtime I/O. This enables basic `PRINT *` and formatted output from device code.

## Risks
Only a subset of I/O is implemented. Passing host-incompatible pointers, descriptors, or unsupported formats can fail. ABI/opcode mismatches between GPU and server code would break offload I/O.

## Test/Build Signals
Tests should compile and run GPU offload programs that print intrinsic scalar values. Build should verify device compilation and linkage with shared RPC support.
