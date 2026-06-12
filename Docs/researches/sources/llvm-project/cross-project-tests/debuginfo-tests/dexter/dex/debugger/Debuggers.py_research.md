# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/debugger/Debuggers.py

## Purpose
This file discovers debugger backends, defines debugger-related CLI options, validates those options, lists debugger availability, and runs debugger controllers in a subprocess.

## Important APIs/Data Structures
`_get_potential_debuggers()` maps option names to debugger classes. CLI helpers are `add_debugger_tool_base_arguments`, `add_debugger_tool_arguments`, `handle_debugger_tool_base_options`, and `handle_debugger_tool_options`. `run_debugger_subprocess` pickles a controller, invokes `dexter.py run-debugger-internal-`, and reloads it. `Debuggers` loads and lists debugger implementations.

## Control Flow
Option registration builds parser groups and defaults. Option handling fills defaults, normalizes paths, and rejects invalid combinations. `Debuggers.load` constructs a backend under a timer. Listing attempts to load every potential debugger and formats availability, version, or error details.

## Dependencies
It imports debugger classes for dbgeng, LLDB, LLDB DAP, and Visual Studio versions, plus `DextIR`, `get_command_infos`, `Timer`, environment helpers, exceptions, `pickle`, `platform`, `subprocess`, `sys`, and temporary files.

## Integration Points
This is the registry used by Dexter's CLI. It connects user options to concrete `DebuggerBase` subclasses and separates debugger execution into a subprocess for isolation and pickling.

## Risks
Importing this module imports every debugger backend, so platform guards in backend packages matter. Some options are meaningful only for specific debuggers and must be warned or rejected carefully. Subprocess execution depends on locating the Dexter entry script.

## Test/Build Signals
Signals include `--list-debuggers` output, option validation errors, successful debugger construction under `Debuggers.load`, and a pickled controller returned after `run_debugger_subprocess`.
