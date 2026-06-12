# Research: sources/llvm-project/libc/shared/rpc.h

## Purpose
Implements the shared-memory RPC transport used between a client and server that can both access the same buffer atomically, including GPU lane-aware synchronization.

## Important APIs/Data Structures
Key types are `rpc::Buffer` (64-byte packet), `Doorbell`, `Header`, `Process<Invert>`, `Port<T>`, `Client`, and `Server`. Important APIs include `Process::allocation_size`, `try_lock`, `unlock`, ownership mailbox helpers, `Port::send`, `recv`, `send_n`, `recv_n`, `Client::open<opcode>`, and `Server::try_open`.

## Control Flow
Clients scan ports, acquire a lock, publish opcode/lane mask, notify the doorbell, then alternate send and receive. Servers scan for pending requests, acquire matching ports, consume packets, and return ownership by inverting outbox bits. Large payload helpers split data over multiple fixed packets.

## Dependencies
Includes `rpc_util.h` and relies on scoped atomic builtins, GNU/MSVC atomic fallbacks, GPU lane intrinsics exposed by `rpc_util.h`, and C++ templates rather than the hosted standard library.

## Integration Points
Used by RPC opcode definitions, dispatch helpers, server handlers, and device libc code that opens RPC ports. Its allocation layout is the ABI for shared buffers between host and device.

## Risks
Correctness depends on mailbox polarity, acquire/release fences, convergent lane behavior, and lock bit manipulation. `MAX_PORT_COUNT` fixes lock storage size, and protocol mismatches between send/recv sequences can deadlock.

## Test/Build Signals
Header-only transport; build coverage comes from any target including shared RPC support. Relevant runtime signals are RPC interface tests using `LIBC_TEST_*` opcodes and GPU/host builds that exercise scoped atomics and lane sizes 1/32/64.
