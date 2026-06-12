# Research: sources/llvm-project/lldb/test/API/macosx/stack-corefile/TestStackCorefile.py

## Purpose
This Python test harness validates the `stack-corefile` Darwin LLDB behavior through `TestStackCorefile(TestBase)`. It drives the LLDB test framework, builds the local fixture when needed, and asserts debugger-visible state such as images, breakpoints, registers, stop reasons, core files, or launch behavior for this scenario.

## Important APIs/Data Structures
- `TestStackCorefile(TestBase)`
- `test(self)`
- `self.getBuildArtifact`
- `process.core`
- `self.build`
- `lldbutil.run_to_source_breakpoint`
- `lldb.SBFileSpec`
- `thread.GetFrameAtIndex`
- `frame.GetValueForVariablePath`
- `self.assertEqual`
- `self.runCmd`
- `process.Kill`

## Control Flow
The test flow is organized around decorators and `TestBase` methods. Decorators gate execution to relevant hosts, architectures, compiler versions, simulator families, or debug-info modes. The methods then call build helpers, create or launch targets, set breakpoints or settings, perform debugger actions, and finish with `expect` or SB API assertions. Key methods/commands seen here:
- `self.build()`
- `(target, process, thread, bkpt) = lldbutil.run_to_source_breakpoint(`
- `self.runCmd("process save-core -s stack " + corefile)`
- `target = self.dbg.CreateTarget("")`
- `process = target.LoadCore(corefile)`
- `self.runCmd("image list")`
- `self.runCmd("bt")`
- `self.runCmd("fr v")`

## Dependencies
- `import os`
- `import re`
- `import subprocess`
- `import lldb`
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test import lldbutil`
- `@no_debug_info_test`
- `@skipUnlessDarwin`
- `@skipIfRemote`

## Integration Points
Integrates with LLDB's API test runner, `Makefile.rules`, the companion files in `stack-corefile`, and Darwin-specific debugserver/Mach-O facilities. Command strings and SB API calls connect the Python assertions to the native fixture outputs. Notable literals include:
- `Test that lldb can create a stack-only corefile, and load the main binary.`
- `process.core`
- `// break here`
- `stack_int`
- `*heap_int`
- `stack_str`
- `heap_str`
- `"stack string"`
- `"heap string"`
- `main.c`
- `process save-core -s stack`
- `image list`
- `bt`
- `fr v`

## Risks
The test is sensitive to Darwin-only services, exact architecture availability, debugserver behavior, codesigning, dSYM/core-file discovery, and LLDB command-output formatting. Skip decorators reduce false failures, but changes to command text, register names, Mach-O load-command interpretation, or platform version reporting can break the assertions even when the fixture still builds.

## Test and Build Signals
Build and execution are signaled through `self.build()`, `runCmd`, SB API state checks, and `expect` assertions in this file. Passing evidence is usually a successful build plus expected command output or SB object state; failure modes include skipped decorators, failed launch/attach/core load, missing modules, unexpected stop reason, or mismatched textual output.
