# Research: sources/llvm-project/lldb/source/Commands/CommandObjectWatchpoint.cpp

## Purpose
Implements LLDB's top-level `watchpoint` command family. The file defines listing, enabling, disabling, deleting, ignoring, modifying, and setting watchpoints, then registers those subcommands under `CommandObjectMultiwordWatchpoint`.

## Important APIs/Data Structures
Uses `CommandObjectParsed`, `CommandObjectRaw`, `CommandObjectMultiword`, `CommandReturnObject`, `Target`, `Watchpoint`, `WatchpointList`, `WatchpointSP`, `OptionGroupOptions`, and `OptionGroupWatchpoint`. `VerifyWatchpointIDs` normalizes watchpoint ID arguments and ranges into `std::vector<uint32_t>`.

## Control Flow
`CommandObjectMultiwordWatchpoint` constructs subcommands and loads them by name. Most subcommands fetch the current `Target`, validate process/watchpoint availability, lock `Target::GetWatchpointList()`, parse optional watchpoint IDs, then call target-level operations such as `EnableWatchpointByID`, `DisableWatchpointByID`, `RemoveWatchpointByID`, or `CreateWatchpoint`. `watchpoint set variable` resolves a frame/global variable to a `ValueObject`, computes address/size/type, and creates a watchpoint. `watchpoint set expression` parses raw options, evaluates an expression to an address, derives size/type, and creates a watchpoint.

## Dependencies
Depends on LLDB breakpoint/watchpoint types, interpreter command infrastructure, option table generation via `CommandOptions.inc`, symbol variable lookup, stack frame expression paths, target/process state, streams, and value objects.

## Integration Points
Option definitions come from `Options.td` blocks for `watchpoint list`, `watchpoint ignore`, `watchpoint modify`, and `watchpoint delete`. The `watchpoint command` subcommand is delegated to `CommandObjectWatchpointCommand.cpp`. Created watchpoints integrate with `Target::CreateWatchpoint` and are displayed through `Watchpoint::GetDescription`.

## Risks
Watchpoint operations require a live process for enable/disable/delete/ignore/modify paths. Range parsing accepts several textual separators and can fail on malformed or incomplete ranges. The checked-in snippet contains duplicated declarations/lines in a few spots, which would be compile risks if present in the active build. Variable watchpoints rely on correct address extraction and may fail for optimized-out or non-addressable values.

## Test/Build Signals
Relevant build signals are successful compilation of `lldbCommands` with generated `CommandOptions.inc` and link availability of breakpoint, target, symbol, and value object libraries. Behavioral tests should cover ID ranges, defaulting to the last created watchpoint, no-watchpoint errors, variable/global resolution, expression evaluation failure, and hardware watchpoint slot limits.
