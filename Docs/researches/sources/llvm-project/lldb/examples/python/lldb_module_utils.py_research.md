# Research: sources/llvm-project/lldb/examples/python/lldb_module_utils.py

## Purpose
This module adds two LLDB commands for inspecting module debug information: `dump-line-tables` and `dump-files`. They help diagnose source path and line-table issues, especially breakpoint mismatches.

## Important APIs/Data Structures
`DumpLineTables` is a command class with `--verbose` output. It walks modules, compile units, and line entries, printing file paths and optionally address ranges. `DumpFiles` is a command class with `--support-files`, printing compile unit paths and optionally every support file referenced by a compile unit.

Both classes define `command_name`, help strings, `create_options`, `get_short_help`, `get_long_help`, constructor, and callable command bodies.

## Control Flow
Each command shell-splits the LLDB command string, parses options with `optparse`, validates the target from `exe_ctx`, resolves each module argument through `target.module[module_path]`, and iterates compile units. `DumpLineTables` prints line entries and marks termination entries where start and end file addresses match. `DumpFiles` prints compile unit full paths and support files when requested.

## Dependencies
The module depends on LLDB, `optparse`, and `shlex`. `string` and `sys` are imported but unused. It relies on `SBModule`, `SBCompileUnit`, `SBLineEntry`, and `SBFileSpec` APIs.

## Integration Points
`__lldb_init_module` registers both command classes through `command script add -o -c`. The commands operate on the current LLDB target and modules already loaded into it.

## Risks
Option parsing exceptions are collapsed to a generic error. `DumpLineTables` does not explicitly reject an empty module list, so it may silently do nothing. Module lookup by user-provided string depends on LLDB's module-indexing behavior. Output can be very large for modules with dense line tables or many support files.

## Test/Build Signals
There are no automated tests. Manual checks require a target with debug info, then running `dump-files <module>`, `dump-files -s <module>`, `dump-line-tables <module>`, and `dump-line-tables -v <module>` and verifying expected compile unit/support-file paths.
