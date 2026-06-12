# Research: sources/llvm-project/lldb/tools/lldb-server/lldb-gdbserver.cpp

## Purpose
This file implements the `lldb-server gdbserver` subcommand, which launches or attaches to a target and speaks the gdb-remote protocol to an LLDB client.

## Important APIs/Data Structures
Important pieces are `NativeProcessManager`, `GDBRemoteCommunicationServerLLGS`, `LLGSOptTable`, `handle_attach`, `handle_launch`, `writeSocketIdToPipe`, `ConnectToRemote`, and `main_gdbserver`.

## Control Flow
`main_gdbserver` installs signals, parses options, configures logging, prepares connection and target arguments, constructs a native process manager and LLGS server, optionally attaches or launches, connects/listens/reverse-connects via `ConnectToRemote`, and runs the main loop until disconnect or error.

## Dependencies
It depends on platform-specific native process managers, gdb-remote server code, LLDB Host connections/pipes/filesystem, LLVM option/error utilities, and shared server logging.

## Integration Points
It is dispatched by `lldb-server.cpp`, can be spawned by platform mode, and communicates with LLDB clients over sockets, file descriptors, or pipes.

## Risks
Attach-by-name is currently a stub returning success. Connection setup must carefully handle file descriptors, named pipes, reverse connections, and shared sockets across platforms.

## Test/Build Signals
Signals include `lldb-server gdbserver --help`, successful listen/connect, launch of a test inferior, attach-by-pid, pipe/named-pipe port reporting, and clean main-loop exit.
