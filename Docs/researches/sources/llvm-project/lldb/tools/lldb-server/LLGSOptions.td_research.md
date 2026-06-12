# Research: sources/llvm-project/lldb/tools/lldb-server/LLGSOptions.td

## Purpose
This TableGen file defines command-line options for `lldb-server gdbserver`.

## Important APIs/Data Structures
It defines helper classes `F`, `R`, and multiclass `SJ`, option groups for connection/general/target selection, and options for fd/named-pipe/pipe, reverse connect, logging, setsid, help, attach, remaining program args, and compatibility `native-regs`.

## Control Flow
TableGen emits `LLGSOptions.inc`, which `lldb-gdbserver.cpp` includes to build its `LLGSOptTable` and parse subcommand arguments.

## Dependencies
It depends on `llvm/Option/OptParser.td`.

## Integration Points
The parsed options control how gdbserver connects to clients, reports chosen ports, launches or attaches to targets, and sets logging behavior.

## Risks
The positional/remaining-args split affects connection versus inferior launch arguments. Backward-compatible no-op options should remain harmless.

## Test/Build Signals
Signals are successful TableGen, `lldb-server gdbserver --help`, and parser behavior for `--fd`, `--pipe`, `--attach`, and `--`.
