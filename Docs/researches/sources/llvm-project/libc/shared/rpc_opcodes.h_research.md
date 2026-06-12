# Research: sources/llvm-project/libc/shared/rpc_opcodes.h

## Purpose
Defines the numeric opcode contract for libc RPC requests.

## Important APIs/Data Structures
Exports `rpc_opcode_t` with `LIBC_NOOP`, process-control, stream I/O, file, host-call, printf, remove/rename/system, and internal test opcodes. Macro helpers encode opcodes under the `c` base byte.

## Control Flow
There is no runtime flow; enum constants are selected by clients and switched on by the server.

## Dependencies
Includes `rpc.h` for shared RPC context and types.

## Integration Points
Consumed by `rpc_server.h` and device/client libc code to agree on operation identity.

## Risks
Opcode values are ABI-like. Reordering or changing values can break client/server compatibility; some declared opcodes such as malloc/free may require handlers elsewhere or future implementation.

## Test/Build Signals
Build signal is successful inclusion in shared RPC clients and server. Runtime signal is server returning `RPC_UNHANDLED_OPCODE` for opcodes not handled by its switch.
