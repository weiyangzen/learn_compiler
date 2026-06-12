# Research: sources/llvm-project/lldb/tools/debugserver/source/libdebugserver.h

## Purpose

`libdebugserver.h` declares the C-callable embedded debugserver entry point.

## Important APIs and Data Structures

- `int debug_server_main(int fd)` runs debugserver protocol handling over an existing descriptor.

## Control Flow

Embedders include the header and call `debug_server_main` with an open communication fd. The implementation owns the remote loop until exit and returns an integer status.

## Dependencies

No external dependencies are included in the header.

## Integration Points

Boundary between host applications and `libdebugserver.cpp`; the descriptor then flows into `RNBSocket::useFD` and `RNBRemote` packet processing.

## Risks

The contract does not specify fd ownership, blocking behavior, or cleanup semantics beyond the return code; callers must infer those from implementation behavior.

## Test and Build Signals

Build signal is link availability of `debug_server_main`. Runtime signal is successful embedded debug sessions over the provided fd.
