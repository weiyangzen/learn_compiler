# Research: sources/llvm-project/lldb/test/API/macosx/ptrauth-address-expressions/TestPtrauthAddressExpressions.py

## Purpose
This Python test harness validates the `ptrauth-address-expressions` Darwin LLDB behavior through `TestPtrauthAddressExpressions(TestBase)`. It drives the LLDB test framework, builds the local fixture when needed, and asserts debugger-visible state such as images, breakpoints, registers, stop reasons, core files, or launch behavior for this scenario.

## Important APIs/Data Structures
- `TestPtrauthAddressExpressions(TestBase)`
- `test(self)`
- `self.isAArch64PAuth`
- `self.skipTest`
- `self.source`
- `self.build`
- `self.target`
- `lldbutil.run_to_source_breakpoint`
- `lldb.SBFileSpec`
- `self.expect`

## Control Flow
The test flow is organized around decorators and `TestBase` methods. Decorators gate execution to relevant hosts, architectures, compiler versions, simulator families, or debug-info modes. The methods then call build helpers, create or launch targets, set breakpoints or settings, perform debugger actions, and finish with `expect` or SB API assertions. Key methods/commands seen here:
- `self.build()`
- `(self.target, process, thread, bkpt) = lldbutil.run_to_source_breakpoint(`
- `self.expect("p fptr", substrs=[self.source])`
- `self.expect("ima loo -va fptr", substrs=[self.source])`
- `self.expect("break set -a fptr", substrs=[self.source])`

## Dependencies
- `import lldb`
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test import lldbutil`
- `@skipIf(archs=no_match(["arm64e"]))`

## Integration Points
Integrates with LLDB's API test runner, `Makefile.rules`, the companion files in `ptrauth-address-expressions`, and Darwin-specific debugserver/Mach-O facilities. Command strings and SB API calls connect the Python assertions to the native fixture outputs. Notable literals include:
- `Test that AArch64 PAC bits are stripped from address expression arguments`
- `main.c`
- `break here`
- `p fptr`
- `ima loo -va fptr`
- `break set -a fptr`
- `Target must support pointer authentication.`
- `arm64e`

## Risks
The test is sensitive to Darwin-only services, exact architecture availability, debugserver behavior, codesigning, dSYM/core-file discovery, and LLDB command-output formatting. Skip decorators reduce false failures, but changes to command text, register names, Mach-O load-command interpretation, or platform version reporting can break the assertions even when the fixture still builds.

## Test and Build Signals
Build and execution are signaled through `self.build()`, `runCmd`, SB API state checks, and `expect` assertions in this file. Passing evidence is usually a successful build plus expected command output or SB object state; failure modes include skipped decorators, failed launch/attach/core load, missing modules, unexpected stop reason, or mismatched textual output.
