# Research: sources/llvm-project/lldb/test/API/macosx/thread_start_bps/TestBreakpointsThreadInit.py

## Purpose
This Python test harness validates the `thread_start_bps` Darwin LLDB behavior through `TestInterruptThreadNames(TestBase)`. It drives the LLDB test framework, builds the local fixture when needed, and asserts debugger-visible state such as images, breakpoints, registers, stop reasons, core files, or launch behavior for this scenario.

## Important APIs/Data Structures
- `TestInterruptThreadNames(TestBase)`
- `test_internal_bps_resolved(self)`
- `test_internal_bps_deleted_on_relaunch(self)`
- `self.build`
- `lldb.SBFileSpec`
- `lldbutil.run_to_source_breakpoint`
- `target.BreakpointCreateByName`
- `self.assertGreater`
- `self.runCmd`
- `self.res.GetOutput`
- `self.assertEqual`
- `process.Kill`

## Control Flow
The test flow is organized around decorators and `TestBase` methods. Decorators gate execution to relevant hosts, architectures, compiler versions, simulator families, or debug-info modes. The methods then call build helpers, create or launch targets, set breakpoints or settings, perform debugger actions, and finish with `expect` or SB API assertions. Key methods/commands seen here:
- `self.build()`
- `target, process, thread, bkpt = lldbutil.run_to_source_breakpoint(`
- `bps.append(target.BreakpointCreateByName(func, module))`
- `self.runCmd("break list --internal")`
- `self.runCmd("run", RUN_SUCCEEDED)`

## Dependencies
- `import time`
- `import lldb`
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test import lldbutil`
- `@skipUnlessDarwin`

## Integration Points
Integrates with LLDB's API test runner, `Makefile.rules`, the companion files in `thread_start_bps`, and Darwin-specific debugserver/Mach-O facilities. Command strings and SB API calls connect the Python assertions to the native fixture outputs. Notable literals include:
- `Test that we get thread names when interrupting a process.`
- `main.c`
- `initial hello`
- `start_wqthread`
- `_pthread_wqthread`
- `_pthread_start`
- `libsystem_c.dylib`
- `libSystem.B.dylib`
- `libsystem_pthread.dylib`
- `break list --internal`
- `run`
- `thread-creation`

## Risks
The test is sensitive to Darwin-only services, exact architecture availability, debugserver behavior, codesigning, dSYM/core-file discovery, and LLDB command-output formatting. Skip decorators reduce false failures, but changes to command text, register names, Mach-O load-command interpretation, or platform version reporting can break the assertions even when the fixture still builds.

## Test and Build Signals
Build and execution are signaled through `self.build()`, `runCmd`, SB API state checks, and `expect` assertions in this file. Passing evidence is usually a successful build plus expected command output or SB object state; failure modes include skipped decorators, failed launch/attach/core load, missing modules, unexpected stop reason, or mismatched textual output.
