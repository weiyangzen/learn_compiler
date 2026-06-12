# Research: sources/llvm-project/lldb/test/API/macosx/tbi-honored/TestTBIHonored.py

## Purpose
This Python test harness validates the `tbi-honored` Darwin LLDB behavior through `TestTBIHonored(TestBase)`. It drives the LLDB test framework, builds the local fixture when needed, and asserts debugger-visible state such as images, breakpoints, registers, stop reasons, core files, or launch behavior for this scenario.

## Important APIs/Data Structures
- `TestTBIHonored(TestBase)`
- `do_variable_access_tests(self, frame)`
- `test(self)`
- `self.assertEqual`
- `frame.variables`
- `self.expect`
- `self.getBuildArtifact`
- `process.core`
- `self.build`
- `lldbutil.run_to_source_breakpoint`
- `lldb.SBFileSpec`
- `self.do_variable_access_tests`

## Control Flow
The test flow is organized around decorators and `TestBase` methods. Decorators gate execution to relevant hosts, architectures, compiler versions, simulator families, or debug-info modes. The methods then call build helpers, create or launch targets, set breakpoints or settings, perform debugger actions, and finish with `expect` or SB API assertions. Key methods/commands seen here:
- `self.expect("expr -- *pb.p", substrs=["15"])`
- `self.expect("frame variable *pb.p", substrs=["15"])`
- `self.expect("expr -- *(int*)0x%x" % addr, substrs=["15"])`
- `self.build()`
- `(target, process, thread, bkpt) = lldbutil.run_to_source_breakpoint(`
- `self.runCmd("process save-core -s stack " + corefile)`
- `target = self.dbg.CreateTarget("")`
- `process = target.LoadCore(corefile)`

## Dependencies
- `import lldb`
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test import lldbutil`
- `@skipUnlessDarwin`
- `@skipIf(archs=no_match(["arm64", "arm64e"]))`
- `@skipIfRemote`

## Integration Points
Integrates with LLDB's API test runner, `Makefile.rules`, the companion files in `tbi-honored`, and Darwin-specific debugserver/Mach-O facilities. Command strings and SB API calls connect the Python assertions to the native fixture outputs. Notable literals include:
- `expr -- *pb.p`
- `frame variable *pb.p`
- `process.core`
- `// break here`
- `expr -- *(int*)0x%x`
- `main.c`
- `process save-core -s stack`
- `p`
- `arm64`
- `arm64e`
- `pb`

## Risks
The test is sensitive to Darwin-only services, exact architecture availability, debugserver behavior, codesigning, dSYM/core-file discovery, and LLDB command-output formatting. Skip decorators reduce false failures, but changes to command text, register names, Mach-O load-command interpretation, or platform version reporting can break the assertions even when the fixture still builds.

## Test and Build Signals
Build and execution are signaled through `self.build()`, `runCmd`, SB API state checks, and `expect` assertions in this file. Passing evidence is usually a successful build plus expected command output or SB object state; failure modes include skipped decorators, failed launch/attach/core load, missing modules, unexpected stop reason, or mismatched textual output.
