# Research: sources/llvm-project/lldb/test/API/macosx/lc-note/addrable-bits/TestAddrableBitsCorefile.py

## Purpose
This Python test harness validates the `lc-note/addrable-bits` Darwin LLDB behavior through `TestAddrableBitsCorefile(TestBase)`. It drives the LLDB test framework, builds the local fixture when needed, and asserts debugger-visible state such as images, breakpoints, registers, stop reasons, core files, or launch behavior for this scenario.

## Important APIs/Data Structures
- `TestAddrableBitsCorefile(TestBase)`
- `initial_setup(self)`
- `test_lc_note_addrable_bits(self)`
- `self.build`
- `self.exe`
- `self.getBuildArtifact`
- `self.corefile`
- `self.initial_setup`
- `self.target`
- `self.dbg.CreateTarget`
- `lldb.SBError`
- `lldbutil.run_to_source_breakpoint`

## Control Flow
The test flow is organized around decorators and `TestBase` methods. Decorators gate execution to relevant hosts, architectures, compiler versions, simulator families, or debug-info modes. The methods then call build helpers, create or launch targets, set breakpoints or settings, perform debugger actions, and finish with `expect` or SB API assertions. Key methods/commands seen here:
- `self.build()`
- `self.target = self.dbg.CreateTarget(self.exe)`
- `(target, process, thread, bkpt) = lldbutil.run_to_source_breakpoint(`
- `cmdinterp.HandleCommand("process save-core %s" % self.corefile, res)`
- `target = self.dbg.CreateTarget("")`
- `process = target.LoadCore(self.corefile)`

## Dependencies
- `import os`
- `import re`
- `import subprocess`
- `import lldb`
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test import lldbutil`
- `@skipIf(archs=no_match(["arm64e"]))`
- `@skipUnlessDarwin`

## Integration Points
Integrates with LLDB's API test runner, `Makefile.rules`, the companion files in `lc-note/addrable-bits`, and Darwin-specific debugserver/Mach-O facilities. Command strings and SB API calls connect the Python assertions to the native fixture outputs. Notable literals include:
- `Test that corefiles with LC_NOTE "addrable bits" load command, creating and reading.`
- `a.out`
- `corefile`
- `break here`
- `main.c`
- `main`
- `process save-core %s`
- `arm64e`

## Risks
The test is sensitive to Darwin-only services, exact architecture availability, debugserver behavior, codesigning, dSYM/core-file discovery, and LLDB command-output formatting. Skip decorators reduce false failures, but changes to command text, register names, Mach-O load-command interpretation, or platform version reporting can break the assertions even when the fixture still builds.

## Test and Build Signals
Build and execution are signaled through `self.build()`, `runCmd`, SB API state checks, and `expect` assertions in this file. Passing evidence is usually a successful build plus expected command output or SB object state; failure modes include skipped decorators, failed launch/attach/core load, missing modules, unexpected stop reason, or mismatched textual output.
