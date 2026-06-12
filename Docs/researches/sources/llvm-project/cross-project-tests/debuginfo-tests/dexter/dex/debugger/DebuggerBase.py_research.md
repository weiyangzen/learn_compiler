# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/debugger/DebuggerBase.py

## Purpose
This file defines Dexter's abstract debugger interface and shared path/watch helpers. Concrete debugger adapters implement this contract for LLDB, DAP, Visual Studio, and dbgeng.

## Important APIs/Data Structures
`watch_is_active(watch_info, path, frame_idx, line_no)` decides whether a `StepExpectInfo` applies at a frame and line. `DebuggerBase` exposes lifecycle hooks, availability/error reporting, debugger identity, breakpoint APIs, launch/step/go APIs, stack and watch collection APIs, expression evaluation, `get_pc`, and relative path conversion helpers.

## Control Flow
Construction attempts `_load_interface()` and stores loading errors without immediately raising. Context-manager entry calls `_custom_init()` and clears breakpoints; exit calls `_custom_exit()`. Public breakpoint methods convert external paths to debugger paths before delegating. Public `get_step_info()` converts debugger paths back to external paths after `_get_step_info()`.

## Dependencies
It imports `abc`, `os`, `sys`, `traceback`, `typing.List`, `unittest`, `SimpleNamespace`, `StepExpectInfo`, `dex.dextIR` classes, `DebuggerException`, and `ReturnCode`.

## Integration Points
All debugger implementations inherit this class. Controllers consume its uniform API. Command watch activation depends on `watch_is_active`, and `Debuggers.list()` reads `is_available`, `loading_error`, and `loading_error_trace`.

## Risks
Subclasses must implement many abstract methods consistently. Loading errors are stored for later reporting, so callers must check `loading_error` or `is_available`. Relative path conversion assumes paths start with `source_root_dir` when enabled.

## Test/Build Signals
Embedded `TestDebuggerBase` validates relative path conversion for breakpoints and step info. End-to-end signals are successful debugger loading and normalized `StepIR` paths.
