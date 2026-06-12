# Research: sources/llvm-project/lldb/source/Commands/CommandOptionsProcessAttach.cpp

## Purpose
Implements option parsing for `process attach`, filling a `ProcessAttachInfo` object from command-line options.

## Important APIs/Data Structures
Defines `CommandOptionsProcessAttach::SetOptionValue` and `GetDefinitions`. The persistent state is `attach_info`, a `ProcessAttachInfo` declared in the header. It consumes generated `g_process_attach_options`.

## Control Flow
`SetOptionValue` maps short options to `ProcessAttachInfo` mutations: continue after attach, parse PID, process plugin name, executable/process name, wait-for-launch, and include existing processes by clearing ignore-existing. `GetDefinitions` returns the generated option table.

## Dependencies
Depends on `CommandOptions.inc`, `OptionDefinition`, `Status`, `FileSpec`, and target/process attach data structures. Several command-completion and host headers are included for option metadata generated elsewhere.

## Integration Points
The option group is used by process attach command implementations outside this file. `Options.td` supplies the user-visible option schema and generated table; the filled `attach_info` is later consumed by target/platform attach code.

## Risks
PID parsing errors must be reported before attach starts. Option group exclusivity comes from generated usage masks, so mismatches between `Options.td` and this switch can cause unreachable or unhandled options. The `-i` option has inverted semantics: it includes existing processes by setting ignore-existing to false.

## Test/Build Signals
Build requires `g_process_attach_options` to include the handled short options. Tests should cover attach by PID, attach by name with wait, include-existing, process plugin selection, and invalid PID diagnostics.
