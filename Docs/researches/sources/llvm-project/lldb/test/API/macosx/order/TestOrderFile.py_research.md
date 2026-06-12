# Research: sources/llvm-project/lldb/test/API/macosx/order/TestOrderFile.py

## Purpose
This Python test harness validates the `order` Darwin LLDB behavior through `OrderFileTestCase(TestBase)`. It drives the LLDB test framework, builds the local fixture when needed, and asserts debugger-visible state such as images, breakpoints, registers, stop reasons, core files, or launch behavior for this scenario.

## Important APIs/Data Structures
- `OrderFileTestCase(TestBase)`
- `test(self)`
- `self.build`
- `self.getBuildArtifact`
- `self.runCmd`
- `self.res.GetOutput`
- `self.assertTrue`

## Control Flow
The test flow is organized around decorators and `TestBase` methods. Decorators gate execution to relevant hosts, architectures, compiler versions, simulator families, or debug-info modes. The methods then call build helpers, create or launch targets, set breakpoints or settings, perform debugger actions, and finish with `expect` or SB API assertions. Key methods/commands seen here:
- `self.build()`
- `self.runCmd("file " + exe, CURRENT_EXECUTABLE_SET)`
- `self.runCmd("image dump symtab -s address %s" % exe)`
- `self.runCmd("run", RUN_COMPLETED)`

## Dependencies
- `import re`
- `import lldb`
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test import lldbutil`
- `@skipUnlessDarwin`

## Integration Points
Integrates with LLDB's API test runner, `Makefile.rules`, the companion files in `order`, and Darwin-specific debugserver/Mach-O facilities. Command strings and SB API calls connect the Python assertions to the native fixture outputs. Notable literals include:
- `Test that debug symbols have the correct order as specified by the order file.`
- `Test debug symbols follow the correct order by the order file.`
- `a.out`
- `Code +.+f3`
- `Code +.+f1`
- `Symbols have correct order by the order file`
- `run`
- `file`
- `image dump symtab -s address %s`

## Risks
The test is sensitive to Darwin-only services, exact architecture availability, debugserver behavior, codesigning, dSYM/core-file discovery, and LLDB command-output formatting. Skip decorators reduce false failures, but changes to command text, register names, Mach-O load-command interpretation, or platform version reporting can break the assertions even when the fixture still builds.

## Test and Build Signals
Build and execution are signaled through `self.build()`, `runCmd`, SB API state checks, and `expect` assertions in this file. Passing evidence is usually a successful build plus expected command output or SB object state; failure modes include skipped decorators, failed launch/attach/core load, missing modules, unexpected stop reason, or mismatched textual output.
