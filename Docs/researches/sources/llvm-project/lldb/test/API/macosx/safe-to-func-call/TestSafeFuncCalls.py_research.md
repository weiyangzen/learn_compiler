# Research: sources/llvm-project/lldb/test/API/macosx/safe-to-func-call/TestSafeFuncCalls.py

## Purpose
This Python test harness validates the `safe-to-func-call` Darwin LLDB behavior through `TestSafeFuncCalls(TestBase)`. It drives the LLDB test framework, builds the local fixture when needed, and asserts debugger-visible state such as images, breakpoints, registers, stop reasons, core files, or launch behavior for this scenario.

## Important APIs/Data Structures
- `TestSafeFuncCalls(TestBase)`
- `test_with_python_api(self)`
- `self.build`
- `self.getBuildArtifact`
- `self.dbg.CreateTarget`
- `self.assertTrue`
- `self.main_source_spec`
- `lldb.SBFileSpec`
- `target.BreakpointCreateByName`
- `target.LaunchSimple`
- `self.get_process_working_directory`
- `lldbutil.get_threads_stopped_at_breakpoint`

## Control Flow
The test flow is organized around decorators and `TestBase` methods. Decorators gate execution to relevant hosts, architectures, compiler versions, simulator families, or debug-info modes. The methods then call build helpers, create or launch targets, set breakpoints or settings, perform debugger actions, and finish with `expect` or SB API assertions. Key methods/commands seen here:
- `self.build()`
- `target = self.dbg.CreateTarget(exe)`
- `break1 = target.BreakpointCreateByName("stopper", "a.out")`
- `process = target.LaunchSimple(None, None, self.get_process_working_directory())`

## Dependencies
- `import lldb`
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test import lldbutil`
- `@skipUnlessDarwin`
- `@add_test_categories(["pyapi"])`

## Integration Points
Integrates with LLDB's API test runner, `Makefile.rules`, the companion files in `safe-to-func-call`, and Darwin-specific debugserver/Mach-O facilities. Command strings and SB API calls connect the Python assertions to the native fixture outputs. Notable literals include:
- `Test function call thread safety.`
- `a.out`
- `main.c`
- `stopper`
- `Failed to stop at breakpoint 1.`
- `Check that the process has two threads when sitting at the stopper() breakpoint`
- `Got both expected threads`
- `It is safe to call functions on the main thread`
- `It is not safe to call functions on the select thread`
- `pyapi`
- `main thread`
- `select thread`

## Risks
The test is sensitive to Darwin-only services, exact architecture availability, debugserver behavior, codesigning, dSYM/core-file discovery, and LLDB command-output formatting. Skip decorators reduce false failures, but changes to command text, register names, Mach-O load-command interpretation, or platform version reporting can break the assertions even when the fixture still builds.

## Test and Build Signals
Build and execution are signaled through `self.build()`, `runCmd`, SB API state checks, and `expect` assertions in this file. Passing evidence is usually a successful build plus expected command output or SB object state; failure modes include skipped decorators, failed launch/attach/core load, missing modules, unexpected stop reason, or mismatched textual output.
