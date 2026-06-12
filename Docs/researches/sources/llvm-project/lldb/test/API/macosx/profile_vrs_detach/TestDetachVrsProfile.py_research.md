# Research: sources/llvm-project/lldb/test/API/macosx/profile_vrs_detach/TestDetachVrsProfile.py

## Purpose
This Python test harness validates the `profile_vrs_detach` Darwin LLDB behavior through `TestDetachVrsProfile(TestBase)`. It drives the LLDB test framework, builds the local fixture when needed, and asserts debugger-visible state such as images, breakpoints, registers, stop reasons, core files, or launch behavior for this scenario.

## Important APIs/Data Structures
- `TestDetachVrsProfile(TestBase)`
- `test_profile_and_detach(self)`
- `do_profile_and_detach(self)`
- `cleanup()`
- `self.build`
- `self.main_source_file`
- `lldb.SBFileSpec`
- `self.do_profile_and_detach`
- `lldbutil.run_to_source_breakpoint`
- `self.dbg.GetCommandInterpreter`
- `lldb.SBCommandReturnObject`
- `self.assertTrue`

## Control Flow
The test flow is organized around decorators and `TestBase` methods. Decorators gate execution to relevant hosts, architectures, compiler versions, simulator families, or debug-info modes. The methods then call build helpers, create or launch targets, set breakpoints or settings, perform debugger actions, and finish with `expect` or SB API assertions. Key methods/commands seen here:
- `self.build()`
- `(target, process, thread, bkpt) = lldbutil.run_to_source_breakpoint(`

## Dependencies
- `import lldb`
- `import lldbsuite.test.lldbutil as lldbutil`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test.decorators import *`
- `import os`
- `import signal`
- `@skipUnlessDarwin`
- `@skipIfRemote`

## Integration Points
Integrates with LLDB's API test runner, `Makefile.rules`, the companion files in `profile_vrs_detach`, and Darwin-specific debugserver/Mach-O facilities. Command strings and SB API calls connect the Python assertions to the native fixture outputs. Notable literals include:
- `There can be many tests in a test case - describe this test here.`
- `main.c`
- `Set a breakpoint here`
- `Hit our breakpoint again.`
- `Got some profile data`
- `Got an event which should be running.`
- `Got the running event`
- `Detached successfully`
- `process packet send failed: %s`

## Risks
The test is sensitive to Darwin-only services, exact architecture availability, debugserver behavior, codesigning, dSYM/core-file discovery, and LLDB command-output formatting. Skip decorators reduce false failures, but changes to command text, register names, Mach-O load-command interpretation, or platform version reporting can break the assertions even when the fixture still builds.

## Test and Build Signals
Build and execution are signaled through `self.build()`, `runCmd`, SB API state checks, and `expect` assertions in this file. Passing evidence is usually a successful build plus expected command output or SB object state; failure modes include skipped decorators, failed launch/attach/core load, missing modules, unexpected stop reason, or mismatched textual output.
