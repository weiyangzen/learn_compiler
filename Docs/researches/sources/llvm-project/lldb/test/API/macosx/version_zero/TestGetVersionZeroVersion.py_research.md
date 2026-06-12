# Research: sources/llvm-project/lldb/test/API/macosx/version_zero/TestGetVersionZeroVersion.py

## Purpose
This Python test harness validates the `version_zero` Darwin LLDB behavior through `TestGetVersionForZero(TestBase)`. It drives the LLDB test framework, builds the local fixture when needed, and asserts debugger-visible state such as images, breakpoints, registers, stop reasons, core files, or launch behavior for this scenario.

## Important APIs/Data Structures
- `TestGetVersionForZero(TestBase)`
- `test_get_version_zero(self)`
- `do_test(self)`
- `SBModule`
- `self.yaml2obj`
- `self.getBuildArtifact`
- `self.do_test`
- `lldbutil.run_to_breakpoint_make_target`
- `target.FindModule`
- `lldb.SBFileSpec`
- `self.assertTrue`

## Control Flow
The test flow is organized around decorators and `TestBase` methods. Decorators gate execution to relevant hosts, architectures, compiler versions, simulator families, or debug-info modes. The methods then call build helpers, create or launch targets, set breakpoints or settings, perform debugger actions, and finish with `expect` or SB API assertions. Key methods/commands seen here:
- None directly declared in this file.

## Dependencies
- `import lldb`
- `from lldbsuite.test.decorators import *`
- `import lldbsuite.test.lldbutil as lldbutil`
- `from lldbsuite.test.lldbtest import *`

## Integration Points
Integrates with LLDB's API test runner, `Makefile.rules`, the companion files in `version_zero`, and Darwin-specific debugserver/Mach-O facilities. Command strings and SB API calls connect the Python assertions to the native fixture outputs. Notable literals include:
- `Read in a library with a version number of 0.0.0, make sure we produce a good version.`
- `Read in a library with a version of 0.0.0. Test SBModule::GetVersion`
- `libDylib.dylib`
- `libDylib.dylib.yaml`
- `Didn't find the libDylib.dylib module`
- `Didn't get into the GetVersion loop`

## Risks
The test is sensitive to Darwin-only services, exact architecture availability, debugserver behavior, codesigning, dSYM/core-file discovery, and LLDB command-output formatting. Skip decorators reduce false failures, but changes to command text, register names, Mach-O load-command interpretation, or platform version reporting can break the assertions even when the fixture still builds.

## Test and Build Signals
Build and execution are signaled through `self.build()`, `runCmd`, SB API state checks, and `expect` assertions in this file. Passing evidence is usually a successful build plus expected command output or SB object state; failure modes include skipped decorators, failed launch/attach/core load, missing modules, unexpected stop reason, or mismatched textual output.
