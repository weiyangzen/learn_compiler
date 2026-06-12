# Research: sources/linux/tools/lib/subcmd/subcmd-config.c

## Purpose
Defines the global `subcmd_config` instance shared by `libsubcmd` modules.

## Important APIs/Data Structures
`struct subcmd_config subcmd_config` is initialized with sentinel string values for `exec_name`, `prefix`, `exec_path`, `exec_path_env`, and `pager_env`.

## Control Flow
No dynamic control flow. Other modules mutate the global through initialization functions such as `exec_cmd_init()` and `pager_init()`.

## Dependencies
Includes `subcmd-config.h`.

## Integration Points
Read by command execution, pager, and option usage code to find executable names, paths, and environment variables.

## Risks
Global mutable configuration is process-wide and not thread-safe. If clients forget initialization, sentinel values may leak into PATH, pager, or exec behavior.

## Test/Build Signals
Tests should verify initial sentinel values and that init functions overwrite them. Build signal is one and only one definition during link.
