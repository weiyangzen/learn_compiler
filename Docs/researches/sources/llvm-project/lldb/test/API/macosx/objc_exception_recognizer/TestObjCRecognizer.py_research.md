# Research: sources/llvm-project/lldb/test/API/macosx/objc_exception_recognizer/TestObjCRecognizer.py

## Purpose
This Python test harness validates the `objc_exception_recognizer` Darwin LLDB behavior through `TestObjCRecognizer(TestBase)`. It drives the LLDB test framework, builds the local fixture when needed, and asserts debugger-visible state such as images, breakpoints, registers, stop reasons, core files, or launch behavior for this scenario.

## Important APIs/Data Structures
- `TestObjCRecognizer(TestBase)`
- `test_exception_recognizer_sub_class(self)`
- `test_exception_recognizer_plain(self)`
- `objc_recognizer_test(self, sub_class)`
- `self.build`
- `self.main_source_file`
- `lldb.SBFileSpec`
- `self.objc_recognizer_test`
- `lldbutil.run_to_source_breakpoint`
- `target.BreakpointCreateForException`
- `lldb.eLanguageTypeObjC`
- `self.assertGreater`

## Control Flow
The test flow is organized around decorators and `TestBase` methods. Decorators gate execution to relevant hosts, architectures, compiler versions, simulator families, or debug-info modes. The methods then call build helpers, create or launch targets, set breakpoints or settings, perform debugger actions, and finish with `expect` or SB API assertions. Key methods/commands seen here:
- `self.build()`
- `(target, process, thread, bkpt) = lldbutil.run_to_source_breakpoint(`
- `exception_bkpt = target.BreakpointCreateForException(`

## Dependencies
- `import lldb`
- `from lldbsuite.test.decorators import *`
- `import lldbsuite.test.lldbutil as lldbutil`
- `from lldbsuite.test.lldbtest import *`
- `@skipUnlessDarwin`

## Integration Points
Integrates with LLDB's API test runner, `Makefile.rules`, the companion files in `objc_exception_recognizer`, and Darwin-specific debugserver/Mach-O facilities. Command strings and SB API calls connect the Python assertions to the native fixture outputs. Notable literals include:
- `Test that the built in ObjC exception throw recognizer works`
- `There can be many tests in a test case - describe this test here.`
- `main.m`
- `Set a breakpoint here for MyException`
- `Set a breakpoint here for plain exception`
- `Got some exception locations`
- `One thread hit exception breakpoint`
- `Got the synthetic argument`
- `Got a valid Exception variable`
- `NSException`
- `Simple exception is right`
- `Subclass exception is right`
- `NSObject`
- `name`

## Risks
The test is sensitive to Darwin-only services, exact architecture availability, debugserver behavior, codesigning, dSYM/core-file discovery, and LLDB command-output formatting. Skip decorators reduce false failures, but changes to command text, register names, Mach-O load-command interpretation, or platform version reporting can break the assertions even when the fixture still builds.

## Test and Build Signals
Build and execution are signaled through `self.build()`, `runCmd`, SB API state checks, and `expect` assertions in this file. Passing evidence is usually a successful build plus expected command output or SB object state; failure modes include skipped decorators, failed launch/attach/core load, missing modules, unexpected stop reason, or mismatched textual output.
