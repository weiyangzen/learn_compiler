# Research: sources/llvm-project/libc/shared/rpc_server.h

## Purpose
Implements host-side handlers for libc RPC opcodes, translating shared-memory RPC packets into stdio, file, process, and host-call operations.

## Important APIs/Data Structures
Important structures include `TempVector`, `TempStorage`, `DummyArgList`, `StructArgList`, `Specifier`, and `MicroParser`. Important functions include `to_stream`, `print_format`, `handle_printf`, `handle_port_impl<num_lanes>`, and `handle_libc_opcodes`.

## Control Flow
`handle_libc_opcodes` dispatches by lane count to a templated switch. Each opcode receives data using `Port::recv`/`recv_n`, performs host C library work, then sends results. Printf handling first receives format strings, computes argument buffer sizes, pulls string arguments, prints under stream locks, and returns counts.

## Dependencies
Includes `rpc.h`, `rpc_opcodes.h`, and hosted C headers `stdio.h`, `stdlib.h`, `string.h`; uses platform shims for unlocked file operations on Windows and Apple.

## Integration Points
Acts as the server endpoint for libc device offload and RPC tests. It depends on opcode values and port sequencing matching client wrappers exactly.

## Risks
Format parsing is intentionally minimal and trusts device-side format diagnostics. Temporary allocations trap no allocation failures in `TempVector::grow`; protocol sequence errors can deadlock; `LIBC_EXIT`/`LIBC_ABORT` deliberately terminate the host process.

## Test/Build Signals
Build signal is host compilation of shared RPC server support. Runtime signals include successful stdio/file RPC tests, printf packed/unpacked variants, lane counts 1/32/64, and `RPC_ERROR` for unsupported lane counts.
