# Research: sources/llvm-project/lldb/test/API/macosx/queues/TestQueues.py

## Purpose
This Python test harness validates the `queues` Darwin LLDB behavior through `TestQueues(TestBase)`. It drives the LLDB test framework, builds the local fixture when needed, and asserts debugger-visible state such as images, breakpoints, registers, stop reasons, core files, or launch behavior for this scenario.

## Important APIs/Data Structures
- `TestQueues(TestBase)`
- `test_with_python_api_queues(self)`
- `test_queue_specific_breakpoints(self)`
- `test_with_python_api_queues_with_backtrace(self)`
- `setUp(self)`
- `check_queue_for_valid_queue_id(self, queue)`
- `describe_threads(self)`
- `check_number_of_threads_owned_by_queue(self, queue, number_threads)`
- `check_queue_kind(self, queue, kind)`
- `check_queues_threads_match_queue(self, queue)`
- `check_queue_breakpoints(self, queue1, queue2, queue_breakpoint)`
- `queues(self)`

## Control Flow
The test flow is organized around decorators and `TestBase` methods. Decorators gate execution to relevant hosts, architectures, compiler versions, simulator families, or debug-info modes. The methods then call build helpers, create or launch targets, set breakpoints or settings, perform debugger actions, and finish with `expect` or SB API assertions. Key methods/commands seen here:
- `self.build()`
- `target = self.dbg.CreateTarget(exe)`
- `break1 = target.BreakpointCreateByName("stopper", "a.out")`
- `process = target.LaunchSimple([], None, self.get_process_working_directory())`
- `process = target.LaunchSimple(`

## Dependencies
- `import os`
- `import lldb`
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test.lldbplatformutil import findBacktraceRecordingDylib`
- `from lldbsuite.test import lldbutil`
- `@skipUnlessDarwin`
- `@add_test_categories(["pyapi"])`
- `@skipIfDarwin # rdar://50379398`

## Integration Points
Integrates with LLDB's API test runner, `Makefile.rules`, the companion files in `queues`, and Darwin-specific debugserver/Mach-O facilities. Command strings and SB API calls connect the Python assertions to the native fixture outputs. Notable literals include:
- `Test queues inspection SB APIs.`
- `main.c`
- `Unknown`
- `Test queues inspection SB APIs without libBacktraceRecording.`
- `Test queues inspection SB APIs with libBacktraceRecording present.`
- `pyapi`
- `Serial queue`
- `Concurrent queue`
- `a.out`
- `stopper`
- `Found user initiated QoS thread`
- `Found user interactive QoS thread`
- `Found utility QoS thread`
- `Found background QoS thread`

## Risks
The test is sensitive to Darwin-only services, exact architecture availability, debugserver behavior, codesigning, dSYM/core-file discovery, and LLDB command-output formatting. Skip decorators reduce false failures, but changes to command text, register names, Mach-O load-command interpretation, or platform version reporting can break the assertions even when the fixture still builds.

## Test and Build Signals
Build and execution are signaled through `self.build()`, `runCmd`, SB API state checks, and `expect` assertions in this file. Passing evidence is usually a successful build plus expected command output or SB object state; failure modes include skipped decorators, failed launch/attach/core load, missing modules, unexpected stop reason, or mismatched textual output.
