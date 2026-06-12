# Research: sources/llvm-project/lldb/tools/lldb-server/LLDBServerUtilities.cpp

## Purpose
This file implements shared logging setup for `lldb-server` subcommands.

## Important APIs/Data Structures
Key pieces are `TestLogHandler`, `GetLogStream`, and `LLDBServerUtilities::SetupLogging`. It uses `Log::EnableLogChannel`, `Args`, `raw_fd_ostream`, and LLVM string splitting.

## Control Flow
`SetupLogging` creates a log handler for a file or stderr, splits `log_channels` on `:`, parses each channel/categories string into `Args`, and enables each log channel. Failures are printed and return `false`.

## Dependencies
It depends on LLDB Utility logging/args/streams and LLVM filesystem/string support.

## Integration Points
Both gdbserver and platform modes call this helper after parsing `--log-file` and `--log-channels`.

## Risks
The colon-separated syntax is compact but easy to misquote in shells. If a log file cannot be opened, logging falls back to stderr rather than failing.

## Test/Build Signals
Signals include successful logging setup with valid channels and expected error output for invalid channels or unwritable log paths.
