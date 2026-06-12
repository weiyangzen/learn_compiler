# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/debugger/dbgeng/probe_process.py

## Purpose
This file probes the current dbgeng debuggee state and converts raw stack frames into Python frame objects with function and source-location information.

## Important APIs/Data Structures
`Frame` stores instruction pointer, scope index, virtual flag, inline frame context, function table entry, symbol description, module/symbol identifiers, optional symbol group, function name, source file, line number, and basename. `main_on_stack` checks whether the executable module's `main` is present. `probe_state` returns a frame list or `None`.

## Control Flow
`probe_state` retrieves a stack trace from `Client.Control`, wraps each frame with `Frame`, and discards states that do not include `main`. `Frame.__init__` queries nearby symbol names, scope symbol groups, inline-aware function names, and inline-aware source lines with fallback to non-inline line lookup.

## Dependencies
It depends on `os` and local `utils.WinError`.

## Integration Points
`setup.step_once` and `DbgEng.launch` use `probe_state` to refresh debugger state. `DbgEng._get_step_info` consumes the returned `Frame` objects and converts them to Dexter IR.

## Risks
The parsing of `self.descr.split("!")[0]` appears fragile because it then indexes characters rather than split fields. Missing line information yields `None` source locations. The `__str__` method references `self.line`, which is not defined.

## Test/Build Signals
Signals are non-`None` frame lists while execution is in or below `main`, and frame objects with populated `function_name`, `source_file`, and `line_no`.
