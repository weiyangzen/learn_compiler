# Research: sources/llvm-project/lldb/test/API/macosx/function-starts/TestFunctionStarts.py

## Purpose
This Python test harness validates the `function-starts` Darwin LLDB behavior through `FunctionStartsTestCase(TestBase)`. It drives the LLDB test framework, builds the local fixture when needed, and asserts debugger-visible state such as images, breakpoints, registers, stop reasons, core files, or launch behavior for this scenario.

## Important APIs/Data Structures
- `FunctionStartsTestCase(TestBase)`
- `test_function_starts_binary(self)`
- `test_function_starts_no_binary(self)`
- `do_function_starts(self, in_memory)`
- `self.build`
- `self.do_function_starts`
- `self.getBuildArtifact`
- `self.runBuildCommand`
- `lldbutil.append_to_process_working_directory`
- `self.addTearDownHook`
- `self.run_platform_command`
- `self.spawnSubprocess`

## Control Flow
The test flow is organized around decorators and `TestBase` methods. Decorators gate execution to relevant hosts, architectures, compiler versions, simulator families, or debug-info modes. The methods then call build helpers, create or launch targets, set breakpoints or settings, perform debugger actions, and finish with `expect` or SB API assertions. Key methods/commands seen here:
- `self.build(dictionary={"CODESIGN": ""}) # Binary is getting stripped later.`
- `target = self.dbg.CreateTarget(None)`
- `bkpt = target.BreakpointCreateByName("dont_strip_me", exe)`

## Dependencies
- `import lldb`
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test import lldbutil`
- `@skipIfRemote`
- `@skipUnlessDarwin`
- `@skipIf(compiler="clang", compiler_version=["<", "13.0"])`

## Integration Points
Integrates with LLDB's API test runner, `Makefile.rules`, the companion files in `function-starts`, and Darwin-specific debugserver/Mach-O facilities. Command strings and SB API calls connect the Python assertions to the native fixture outputs. Notable literals include:
- `Test that we read the function starts section.`
- `StripMe`
- `Test that we make synthetic symbols when we have the binary.`
- `Test that we make synthetic symbols when we don't have the binary`
- `clang`
- `Got a vaid empty target.`
- `dont_strip_me`
- `Didn't set the dont_strip_me bkpt.`
- `Didn't hit my breakpoint.`
- `Couldn't backtrace.`
- `strip`
- `-u`
- `-x`
- `-S`

## Risks
The test is sensitive to Darwin-only services, exact architecture availability, debugserver behavior, codesigning, dSYM/core-file discovery, and LLDB command-output formatting. Skip decorators reduce false failures, but changes to command text, register names, Mach-O load-command interpretation, or platform version reporting can break the assertions even when the fixture still builds.

## Test and Build Signals
Build and execution are signaled through `self.build()`, `runCmd`, SB API state checks, and `expect` assertions in this file. Passing evidence is usually a successful build plus expected command output or SB object state; failure modes include skipped decorators, failed launch/attach/core load, missing modules, unexpected stop reason, or mismatched textual output.
