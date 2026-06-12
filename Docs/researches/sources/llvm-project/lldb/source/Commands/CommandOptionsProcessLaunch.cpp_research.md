# Research: sources/llvm-project/lldb/source/Commands/CommandOptionsProcessLaunch.cpp

## Purpose
Implements option parsing for `process launch`, translating command-line options into a `ProcessLaunchInfo` plus a separate ASLR lazy boolean.

## Important APIs/Data Structures
Defines `CommandOptionsProcessLaunch::SetOptionValue` and `GetDefinitions`. Mutates `launch_info` (`ProcessLaunchInfo`) and `disable_aslr` (`LazyBool`). Uses `FileAction`, `FileSpec`, `HostInfo`, `Platform`, and generated `g_process_launch_options`.

## Control Flow
`SetOptionValue` switches on generated short options. It sets launch flags for stop-at-entry, terminal launch, and memory tagging; creates file actions for stdio redirection or `/dev/null`; sets plugin, working directory, shell, environment entries, architecture, and shell argument expansion; and creates a user-entry breakpoint for `-m`.

## Dependencies
Depends on host file system defaults, platform architecture augmentation, target entry breakpoint creation, option boolean parsing, and `CommandOptions.inc`.

## Integration Points
Consumed by the `process launch` command path. `Options.td` defines the schema and groups; this file is the runtime bridge to `ProcessLaunchInfo`, which later drives platform/process launch.

## Risks
`-m` assumes a target is present before calling `CreateBreakpointAtUserEntry`; callers must provide an execution context. Boolean options report parse errors and stop option processing. Stdio file actions silently do nothing if `FileAction::Open` fails. ASLR is tracked outside `launch_info`, so callers must remember to apply `disable_aslr`.

## Test/Build Signals
Build requires generated launch options and host/platform symbols. Tests should cover stdio redirection, no-stdio, shell and shell expansion, architecture override, environment insertion, stop-at-entry vs stop-at-user-entry, invalid boolean diagnostics, and memory-tagging flag propagation.
