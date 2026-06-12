# Research: sources/llvm-project/lldb/source/Commands/CommandObjectLog.cpp

## Purpose

`CommandObjectLog.cpp` implements LLDB's `log` command family. It exposes subcommands for enabling, disabling, listing, and dumping LLDB internal logging channels, plus a nested `log timers` command for LLDB performance timer controls.

## Important APIs and Data Structures

- Top-level command: `CommandObjectLog`, a `CommandObjectMultiword` registered with `enable`, `disable`, `list`, `dump`, and `timers`.
- Parsed subcommands: `CommandObjectLogEnable`, `CommandObjectLogDisable`, `CommandObjectLogList`, `CommandObjectLogDump`, and timer parsed commands for `enable`, `disable`, `dump`, `reset`, and `increment`.
- Option classes use generated `CommandOptions.inc` tables: `g_log_enable_options` and `g_log_dump_options`.
- `CommandObjectLogEnable::CommandOptions` stores `FileSpec log_file`, `OptionValueUInt64 buffer_size`, `LogHandlerKind handler`, and `uint32_t log_options`.
- Logging backend APIs include `Debugger::EnableLog()`, `Log::DisableAllLogChannels()`, `Log::DisableLogChannel()`, `Log::ListChannels()`, `Log::ListAllLogChannels()`, `Log::ListChannelCategories()`, and `Log::DumpLogChannel()`.
- Timer backend APIs include `Timer::SetDisplayDepth()`, `Timer::DumpCategoryTimes()`, `Timer::ResetCategoryTimes()`, and `Timer::SetQuiet()`.

## Control Flow

Completion for enable/disable is centralized in `CompleteEnableDisable()`: argument zero completes log channels, later arguments complete categories for the selected channel. `log enable` validates at least a channel plus one category, checks handler-specific option constraints, resolves optional output files, shifts the channel argument off, and calls `Debugger::EnableLog()`.

`log disable` requires a channel, shifts it away, disables all channels for the special channel name `all`, or calls `Log::DisableLogChannel()` for selected categories. `log list` either lists all channels or iterates requested channels and lists categories. `log dump` opens either a requested output file or the debugger output descriptor, then dumps a circular-buffer channel through `Log::DumpLogChannel()`.

The nested `log timers` object registers timer commands. Timer enable accepts an optional unsigned depth and uses `UINT32_MAX` when no depth is given. Timer disable dumps accumulated category times before setting display depth to zero. Timer dump and reset are direct backend calls, and `increment` parses a boolean and toggles quiet mode with the inverse value.

## Dependencies

This file depends on the command interpreter framework (`CommandObjectParsed`, `CommandObjectMultiword`, `CommandReturnObject`, `Options`), option parsing helpers (`OptionArgParser`, `OptionValueUInt64`), filesystem abstractions (`FileSpec`, `FileSystem`, `File`, `raw_fd_ostream`), and LLDB utility logging/timing facilities (`Log`, `Timer`). It also depends on generated option definitions from `CommandOptions.inc`.

## Integration Points

The constructor installs the `log` command tree into LLDB's command system. The command implementations bridge user input to debugger-wide logging state, channel/category registries, file-backed log output, circular-buffer dump output, and global timer display state. Completion hooks integrate with LLDB's interactive command completion.

## Risks

Handler validation is important: circular logging requires a buffer size, file paths only make sense for stream handlers, and buffer sizes are only accepted for circular/stream handlers. File descriptor lifetime is subtle in `log dump`: output to a user file owns and closes the descriptor, while debugger output must not be closed. Timer commands mutate process-wide LLDB diagnostic state, so repeated invocations can affect later diagnostics.

## Test/Build Signals

Build signals include successful compilation of generated log option tables and inclusion of `CommandOptions.inc` under both `LLDB_OPTIONS_log_enable` and `LLDB_OPTIONS_log_dump`. Behavioral signals include correct channel/category completion, successful `log enable` with valid handler combinations, rejection of invalid handler/file/buffer combinations, `log disable all` clearing channels, `log list` producing channel/category output, `log dump` writing to debugger output or a file, and timer commands changing `Timer` output/reset behavior.
