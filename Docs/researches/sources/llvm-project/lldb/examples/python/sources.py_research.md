# Research: sources/llvm-project/lldb/examples/python/sources.py

## Purpose
`sources.py` installs an LLDB command named `info_sources` that lists compile-unit source files for either selected modules or all modules in the current target.

## Important APIs and Data Structures
`dump_module_sources(module, result)` prints the module file and each compile unit's file. `info_sources()` is the command callback; it parses module names with `shlex.split()`, gets `exe_ctx.target`, and decides whether to look up named modules or iterate over `target.modules`. `__lldb_init_module()` registers the command with `command script add`.

## Control Flow
When imported by LLDB, the module adds `sources.info_sources` as `info_sources`. At command execution, no arguments means all modules are traversed. Arguments are treated as module lookup keys with `target.module[module_name]`; each resolved module is passed to `dump_module_sources()`.

## Dependencies
The file depends on `lldb` and `shlex`. It relies on the target's module collection and compile-unit debug information.

## Integration Points
The command integrates with LLDB's `SBTarget`, module lookup syntax, `SBModule.compile_units`, and command result stream. It is a simple example of using Python iteration over LLDB collections.

## Risks
Invalid module names silently produce no output because `dump_module_sources()` only prints when `module` is truthy. There is no option parsing or error status for missing targets/modules. Output quality depends entirely on debug info and compile-unit file specs.

## Test/Build Signals
No tests are present. A smoke test is importing the script, running `info_sources` on a target with debug info, and then running `info_sources <module>` for a known module. A stripped binary should still print modules but may have few or no compile units.
