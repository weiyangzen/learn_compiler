# Research: sources/llvm-project/lldb/tools/lldb-server/PlatformOptions.td

## Purpose
This TableGen file defines command-line options for `lldb-server platform`.

## Important APIs/Data Structures
It defines helper classes and option groups for connection/general options. Options include `--listen`, `--socket-file`, `--gdbserver-port`, hidden `--child-platform-fd`, `--server`, logging aliases, hidden compatibility flags, help, and remaining inferior args.

## Control Flow
TableGen emits `PlatformOptions.inc`, which `lldb-platform.cpp` includes to construct `PlatformOptTable` and parse platform-mode CLI arguments.

## Dependencies
It depends on `llvm/Option/OptParser.td`.

## Integration Points
The options control platform-server listener setup, socket handoff to child processes, gdbserver port management, persistent server mode, and logging.

## Risks
`--child-platform-fd` is internal but security-sensitive because it hands a socket to a child. `--gdbserver-port` is meaningful only for TCP protocols.

## Test/Build Signals
Signals are successful TableGen, `lldb-server platform --help`, listener setup for TCP/unix sockets, socket-file output, and child-fd handoff tests.
