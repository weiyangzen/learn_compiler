# Research: sources/llvm-project/lldb/examples/python/disassembly_mode.py

## Purpose
This module adds the LLDB command `toggle-disassembly`, which switches stop display settings between normal source mode and a compact disassembly-only mode.

## Important APIs/Data Structures
`DisassemblyMode` is a callable command class. It stores the original values of `stop-disassembly-count`, `stop-disassembly-display`, `stop-line-count-before`, and `stop-line-count-after`. It uses `SBCommandReturnObject` and `SBCommandInterpreter.HandleCommand` to get and set settings.

## Control Flow
On construction, the command object stores current settings and marks mode as off. On first call it stores state again, sets disassembly display to `always`, count to `8`, and source line counts to `0`, then reports mode on. On the next call it restores the saved settings and reports mode off.

## Dependencies
The only import is `lldb`. The implementation depends on LLDB settings output containing `" = "` followed by the setting value.

## Integration Points
`__lldb_init_module` registers a command class with `command script add -o -c disassembly_mode.DisassemblyMode toggle-disassembly`. The command mutates persistent debugger settings in the active LLDB session.

## Risks
Parsing `settings show` output with `split(" = ")[1]` is brittle if LLDB output changes or includes unexpected formatting. If setting writes fail, the result is ignored. State is stored per command object; external setting changes while the mode is on may be overwritten when toggling off.

## Test/Build Signals
There are no tests. Manual validation is importing the module in LLDB, running `toggle-disassembly` twice, and checking `settings show` values before/on/off.
