# Research: sources/llvm-project/lldb/source/Commands/CommandOptionsProcessLaunch.h

## Purpose
Declares the reusable option group for `process launch`.

## Important APIs/Data Structures
Defines `CommandOptionsProcessLaunch`, derived from `OptionGroup`, with `SetOptionValue`, `OptionParsingStarting`, `GetDefinitions`, public `ProcessLaunchInfo launch_info`, and public `LazyBool disable_aslr`.

## Control Flow
Construction resets state through `OptionParsingStarting(nullptr)`. Each parse start clears `launch_info` and resets `disable_aslr` to `eLazyBoolCalculate`.

## Dependencies
Includes `ProcessLaunchInfo.h` for launch configuration and `Options.h` for the option-group interface.

## Integration Points
Used by process-launch command code to collect launch settings before invoking target/platform launch APIs. Its option definitions are generated from the `process launch` block in `Options.td`.

## Risks
Public mutable state requires callers to respect the option parsing lifecycle. `disable_aslr` lives beside, not inside, `launch_info`, creating a possible integration omission when launch behavior is assembled.

## Test/Build Signals
Compilation verifies overrides and available launch types. Tests should run repeated parse invocations to ensure stale launch actions and ASLR settings are cleared.
