# Research: sources/llvm-project/lldb/test/API/macosx/format/TestFunctionNameWithoutArgs.py

## Purpose
This Python test harness validates the `format` Darwin LLDB behavior through `TestFunctionNameWithoutArgs(TestBase)`. It drives the LLDB test framework, builds the local fixture when needed, and asserts debugger-visible state such as images, breakpoints, registers, stop reasons, core files, or launch behavior for this scenario.

## Important APIs/Data Structures
- `TestFunctionNameWithoutArgs(TestBase)`
- `test_function_name_without_args(self)`
- `self.build`
- `self.createTestTarget`
- `target.LaunchSimple`
- `self.get_process_working_directory`
- `self.runCmd`
- `self.expect`
- `frame.index`

## Control Flow
The test flow is organized around decorators and `TestBase` methods. Decorators gate execution to relevant hosts, architectures, compiler versions, simulator families, or debug-info modes. The methods then call build helpers, create or launch targets, set breakpoints or settings, perform debugger actions, and finish with `expect` or SB API assertions. Key methods/commands seen here:
- `self.build()`
- `target.LaunchSimple(None, None, self.get_process_working_directory())`
- `self.runCmd("run", RUN_SUCCEEDED)`
- `self.expect(`
- `self.runCmd(`
- `'settings set frame-format "frame #${frame.index}: ${function.name-without-args}\n"'`

## Dependencies
- `import lldb`
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test.lldbtest import *`
- `@skipUnlessDarwin`
- `@no_debug_info_test`

## Integration Points
Integrates with LLDB's API test runner, `Makefile.rules`, the companion files in `format`, and Darwin-specific debugserver/Mach-O facilities. Command strings and SB API calls connect the Python assertions to the native fixture outputs. Notable literals include:
- `run`
- `bt`
- `settings set frame-format "frame #${frame.index}: ${function.name-without-args} "`
- `stop reason = hit program assert`
- `libsystem_kernel.dylib`__pthread_kill`
- `frame #0: __pthread_kill`

## Risks
The test is sensitive to Darwin-only services, exact architecture availability, debugserver behavior, codesigning, dSYM/core-file discovery, and LLDB command-output formatting. Skip decorators reduce false failures, but changes to command text, register names, Mach-O load-command interpretation, or platform version reporting can break the assertions even when the fixture still builds.

## Test and Build Signals
Build and execution are signaled through `self.build()`, `runCmd`, SB API state checks, and `expect` assertions in this file. Passing evidence is usually a successful build plus expected command output or SB object state; failure modes include skipped decorators, failed launch/attach/core load, missing modules, unexpected stop reason, or mismatched textual output.
