# Research: sources/llvm-project/lldb/test/API/macosx/save_crashlog/TestSaveCrashlog.py

## Purpose
This Python test harness validates the `save_crashlog` Darwin LLDB behavior through `TestSaveCrashlog(TestBase)`. It drives the LLDB test framework, builds the local fixture when needed, and asserts debugger-visible state such as images, breakpoints, registers, stop reasons, core files, or launch behavior for this scenario.

## Important APIs/Data Structures
- `TestSaveCrashlog(TestBase)`
- `test_save_crashlog(self)`
- `save_crashlog(self)`
- `self.build`
- `self.main_source_file`
- `lldb.SBFileSpec`
- `self.save_crashlog`
- `lldbutil.run_to_source_breakpoint`
- `self.runCmd`
- `lldb.macosx.crashlog`
- `self.getBuildDir`
- `self.assertTrue`

## Control Flow
The test flow is organized around decorators and `TestBase` methods. Decorators gate execution to relevant hosts, architectures, compiler versions, simulator families, or debug-info modes. The methods then call build helpers, create or launch targets, set breakpoints or settings, perform debugger actions, and finish with `expect` or SB API assertions. Key methods/commands seen here:
- `self.build()`
- `(target, process, thread, bkpt) = lldbutil.run_to_source_breakpoint(`
- `self.runCmd("command script import lldb.macosx.crashlog")`
- `self.runCmd("save_crashlog '%s'" % (out_file))`

## Dependencies
- `import os`
- `import lldb`
- `import lldbsuite.test.lldbutil as lldbutil`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test.decorators import *`
- `@skipUnlessDarwin`

## Integration Points
Integrates with LLDB's API test runner, `Makefile.rules`, the companion files in `save_crashlog`, and Darwin-specific debugserver/Mach-O facilities. Command strings and SB API calls connect the Python assertions to the native fixture outputs. Notable literals include:
- `Test that the save_crashlog command functions`
- `There can be many tests in a test case - describe this test here.`
- `main.c`
- `I was called`
- `command script import lldb.macosx.crashlog`
- `crash.log`
- `We wrote our file`
- `Found thread header`
- `Found call_me line in stack`
- `Found main binary UUID`
- `Found main line in call stack`
- `save_crashlog '%s'`
- `r`
- `Thread 0:`

## Risks
The test is sensitive to Darwin-only services, exact architecture availability, debugserver behavior, codesigning, dSYM/core-file discovery, and LLDB command-output formatting. Skip decorators reduce false failures, but changes to command text, register names, Mach-O load-command interpretation, or platform version reporting can break the assertions even when the fixture still builds.

## Test and Build Signals
Build and execution are signaled through `self.build()`, `runCmd`, SB API state checks, and `expect` assertions in this file. Passing evidence is usually a successful build plus expected command output or SB object state; failure modes include skipped decorators, failed launch/attach/core load, missing modules, unexpected stop reason, or mismatched textual output.
