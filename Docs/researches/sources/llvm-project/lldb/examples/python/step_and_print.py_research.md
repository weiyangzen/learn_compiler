# Research: sources/llvm-project/lldb/examples/python/step_and_print.py

## Purpose
`step_and_print.py` installs an LLDB command alias `sap` that performs a synchronous source-level step-over and then prints local variables, optionally filtered by command arguments passed to `frame variable`.

## Important APIs and Data Structures
`StepAndPrint` is a callable command object. Its `__call__()` method receives `debugger`, `command`, `exe_ctx`, and `result`. `get_short_help()` provides command help text. `__lldb_init_module()` registers the command class with `command script add -c step_and_print.StepAndPrint sap`.

## Control Flow
When invoked, the command saves the debugger's async mode, sets async mode to false so `thread step-over` completes before the next command runs, executes `thread step-over`, prints a separator, executes `frame variable <command>`, and restores the previous async mode.

## Dependencies
The only dependency is `lldb`. The implementation relies on LLDB command interpreter commands rather than lower-level SB thread/frame APIs.

## Integration Points
The command integrates with LLDB's Python command object protocol and the command interpreter. It composes built-in commands instead of directly stepping an `SBThread`, making it easy to use but dependent on command names and output behavior.

## Risks
If `thread step-over` fails or process state changes unexpectedly, the script still proceeds to `frame variable`. There is no `try/finally`, so an exception before `SetAsync(old_async)` could leave async mode changed. The separator `print()` does not write to the LLDB result stream. The command assumes the selected thread/frame are valid.

## Test/Build Signals
No tests are included. A smoke test is importing the script, stopping at a breakpoint, running `sap`, and verifying that execution advances one source line and local variables are printed. Also test `sap varname` to confirm argument forwarding.
