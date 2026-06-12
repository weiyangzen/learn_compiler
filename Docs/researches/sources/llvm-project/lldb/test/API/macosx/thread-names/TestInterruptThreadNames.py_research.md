# Research: sources/llvm-project/lldb/test/API/macosx/thread-names/TestInterruptThreadNames.py

## Purpose
This Python test harness validates the `thread-names` Darwin LLDB behavior through `TestInterruptThreadNames(TestBase)`. It drives the LLDB test framework, builds the local fixture when needed, and asserts debugger-visible state such as images, breakpoints, registers, stop reasons, core files, or launch behavior for this scenario.

## Important APIs/Data Structures
- `TestInterruptThreadNames(TestBase)`
- `test_with_python_api(self)`
- `wait_until_program_setup_complete(self, process, listener)`
- `wait_for_running(self, process, listener)`
- `wait_for_stop(self, process, listener)`
- `check_number_of_threads(self, process)`
- `check_expected_threads_present(self, main_thread, second_thread, third_thread)`
- `self.build`
- `self.getBuildArtifact`
- `self.dbg.CreateTarget`
- `self.assertTrue`
- `target.GetLaunchInfo`

## Control Flow
The test flow is organized around decorators and `TestBase` methods. Decorators gate execution to relevant hosts, architectures, compiler versions, simulator families, or debug-info modes. The methods then call build helpers, create or launch targets, set breakpoints or settings, perform debugger actions, and finish with `expect` or SB API assertions. Key methods/commands seen here:
- `self.build()`
- `target = self.dbg.CreateTarget(exe)`

## Dependencies
- `import time`
- `import lldb`
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test import lldbutil`
- `@skipUnlessDarwin`
- `@add_test_categories(["pyapi"])`

## Integration Points
Integrates with LLDB's API test runner, `Makefile.rules`, the companion files in `thread-names`, and Darwin-specific debugserver/Mach-O facilities. Command strings and SB API calls connect the Python assertions to the native fixture outputs. Notable literals include:
- `Test that we get thread names when interrupting a process.`
- `a.out`
- `Unable to add listener to process`
- `Check that process is up and running`
- `pyapi`
- `Check that the process has three threads when sitting at the stopper() breakpoint`
- `Got all three expected threads`
- `main thread`
- `second thread`
- `third thread`
- `Check that process is paused`
- `threads_up_and_running`
- `arm64`
- `armv7`

## Risks
The test is sensitive to Darwin-only services, exact architecture availability, debugserver behavior, codesigning, dSYM/core-file discovery, and LLDB command-output formatting. Skip decorators reduce false failures, but changes to command text, register names, Mach-O load-command interpretation, or platform version reporting can break the assertions even when the fixture still builds.

## Test and Build Signals
Build and execution are signaled through `self.build()`, `runCmd`, SB API state checks, and `expect` assertions in this file. Passing evidence is usually a successful build plus expected command output or SB object state; failure modes include skipped decorators, failed launch/attach/core load, missing modules, unexpected stop reason, or mismatched textual output.
