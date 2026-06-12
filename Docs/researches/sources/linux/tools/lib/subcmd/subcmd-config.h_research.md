# Research: sources/linux/tools/lib/subcmd/subcmd-config.h

## Purpose
Declares the shared configuration structure for `libsubcmd`.

## Important APIs/Data Structures
`struct subcmd_config` contains `exec_name`, `prefix`, `exec_path`, `exec_path_env`, and `pager_env`. The header declares `extern struct subcmd_config subcmd_config`.

## Control Flow
No runtime flow. Modules read/write the global fields.

## Dependencies
No external includes.

## Integration Points
Included by `exec-cmd.c`, `pager.c`, `parse-options.c`, and other command framework files.

## Risks
No initialization API is enforced at the type level. All fields are borrowed pointers, so callers must ensure their lifetime is long enough.

## Test/Build Signals
Compile and link should resolve the extern to `subcmd-config.c`. Runtime tests should initialize every field before command execution.
