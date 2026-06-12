# Research: sources/llvm-project/lldb/include/lldb/Interpreter/OptionGroupWatchpoint.h

## Purpose
Declares a common option group for watchpoint commands, covering watched byte size and access kind.

## Important APIs/Data Structures
`OptionGroupWatchpoint` derives from `OptionGroup`, implements the standard option-group virtuals, and defines `WatchType` values `eWatchRead`, `eWatchWrite`, `eWatchReadWrite`, and `eWatchInvalid`. It stores an `OptionValueUInt64 watch_size` plus the selected watch type and a `watch_type_specified` flag.

## Control Flow
Option parsing resets size/type state, then each watchpoint option updates the numeric size or access mode. The command later reads the fields to create or modify watchpoints with the requested hardware/software watch behavior.

## Dependencies
Depends on `Options.h` and `OptionValueUInt64.h`, reusing LLDB numeric parsing, min/max handling, and option-set validation.

## Integration Points
Integrated by watchpoint creation commands and any command that needs consistent read/write/size option semantics. It translates command options into target watchpoint configuration.

## Risks
Watchpoint size limits are target-dependent, so this header only captures user intent. Risks include accepting a size that later fails target validation, mishandling unspecified versus default watch type, and stale option definitions if new watch modes are added.

## Test/Build Signals
Build coverage comes from LLDB command and settings compilation: virtual overrides must match `OptionValue` or `OptionGroup`, type tags must stay in sync with `OptionValue::Type`, and parser errors surface through `Status`/`llvm::Error`. Runtime signals are command option parsing, tab completion, settings dump/JSON output, and reset-to-default behavior.
