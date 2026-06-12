# Research: sources/llvm-project/lldb/test/API/macosx/universal/TestUniversal.py

## Purpose
This Python test harness validates the `universal` Darwin LLDB behavior through `UniversalTestCase(TestBase)`. It drives the LLDB test framework, builds the local fixture when needed, and asserts debugger-visible state such as images, breakpoints, registers, stop reasons, core files, or launch behavior for this scenario.

## Important APIs/Data Structures
- `UniversalTestCase(TestBase)`
- `setUp(self)`
- `test_sbdebugger_create_target_with_file_and_target_triple(self)`
- `test_process_launch_for_universal(self)`
- `test_process_attach_with_wrong_arch(self)`
- `haswellOrLater()`
- `self.line`
- `SBDebugger.CreateTargetWithFileAndTargetTriple`
- `self.build`
- `self.getBuildArtifact`
- `self.dbg.CreateTargetWithFileAndTargetTriple`
- `self.assertTrue`

## Control Flow
The test flow is organized around decorators and `TestBase` methods. Decorators gate execution to relevant hosts, architectures, compiler versions, simulator families, or debug-info modes. The methods then call build helpers, create or launch targets, set breakpoints or settings, perform debugger actions, and finish with `expect` or SB API assertions. Key methods/commands seen here:
- `"""Test the SBDebugger.CreateTargetWithFileAndTargetTriple() API."""`
- `self.build()`
- `target = self.dbg.CreateTargetWithFileAndTargetTriple(`
- `self.expect("image list -t -b", substrs=["x86_64-apple-macosx10.9.0 testit"])`
- `self.expect("target list", substrs=["testit", "arch=x86_64-apple-macosx10.10"])`
- `process = target.LaunchSimple(None, None, self.get_process_working_directory())`
- `self.expect(`
- `self.runCmd("run", RUN_SUCCEEDED)`
- `self.expect("image list -A -b", substrs=["x86_64h testit"])`
- `self.runCmd("continue")`
- `self.expect("image list -A -b", substrs=["x86_64 testit"])`
- `bkpt = target.BreakpointCreateBySourceRegex("sleep", lldb.SBFileSpec("main.c"))`

## Dependencies
- `import unittest`
- `import os`
- `import lldb`
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test import lldbutil`
- `@add_test_categories(["pyapi"])`
- `@skipUnlessDarwin`
- `@unittest.skipUnless(`
- `@skipIfDarwinEmbedded # this test file assumes we're targetting an x86 system`
- `@skipIf(compiler="clang", compiler_version=["<", "7.0"])`

## Integration Points
Integrates with LLDB's API test runner, `Makefile.rules`, the companion files in `universal`, and Darwin-specific debugserver/Mach-O facilities. Command strings and SB API calls connect the Python assertions to the native fixture outputs. Notable literals include:
- `Test aspects of lldb commands on universal binaries.`
- `AVX2`
- `Test the SBDebugger.CreateTargetWithFileAndTargetTriple() API.`
- `requires x86_64`
- `Test process launch of a universal binary.`
- `sysctl`
- `machdep.cpu`
- `main.c`
- `// Set break point at this line.`
- `testit`
- `x86_64-apple-macosx10.10`
- `image list -t -b`
- `target list`
- `pyapi`

## Risks
The test is sensitive to Darwin-only services, exact architecture availability, debugserver behavior, codesigning, dSYM/core-file discovery, and LLDB command-output formatting. Skip decorators reduce false failures, but changes to command text, register names, Mach-O load-command interpretation, or platform version reporting can break the assertions even when the fixture still builds.

## Test and Build Signals
Build and execution are signaled through `self.build()`, `runCmd`, SB API state checks, and `expect` assertions in this file. Passing evidence is usually a successful build plus expected command output or SB object state; failure modes include skipped decorators, failed launch/attach/core load, missing modules, unexpected stop reason, or mismatched textual output.
