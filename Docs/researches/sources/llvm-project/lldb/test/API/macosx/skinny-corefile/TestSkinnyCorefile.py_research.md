# Research: sources/llvm-project/lldb/test/API/macosx/skinny-corefile/TestSkinnyCorefile.py

## Purpose
This Python test harness validates the `skinny-corefile` Darwin LLDB behavior through `TestSkinnyCorefile(TestBase)`. It drives the LLDB test framework, builds the local fixture when needed, and asserts debugger-visible state such as images, breakpoints, registers, stop reasons, core files, or launch behavior for this scenario.

## Important APIs/Data Structures
- `TestSkinnyCorefile(TestBase)`
- `test_lc_note(self)`
- `self.build`
- `self.aout_exe`
- `self.getBuildArtifact`
- `self.aout_dsym`
- `self.to_be_removed_dylib`
- `self.to_be_removed_dsym`
- `self.corefile`
- `process.core`
- `self.dsym_for_uuid`
- `self.hide_dir`

## Control Flow
The test flow is organized around decorators and `TestBase` methods. Decorators gate execution to relevant hosts, architectures, compiler versions, simulator families, or debug-info modes. The methods then call build helpers, create or launch targets, set breakpoints or settings, perform debugger actions, and finish with `expect` or SB API assertions. Key methods/commands seen here:
- `self.build()`
- `(target, process, t, bp) = lldbutil.run_to_source_breakpoint(`
- `self.runCmd("bt")`
- `self.runCmd("image list")`
- `self.runCmd("process save-core " + self.corefile)`
- `self.target = self.dbg.CreateTarget("")`
- `self.process = self.target.LoadCore(self.corefile)`

## Dependencies
- `import os`
- `import re`
- `import subprocess`
- `import lldb`
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test import lldbutil`
- `@skipIf(`
- `@skipUnlessDarwin`
- `@skipIfRemote`

## Integration Points
Integrates with LLDB's API test runner, `Makefile.rules`, the companion files in `skinny-corefile`, and Darwin-specific debugserver/Mach-O facilities. Command strings and SB API calls connect the Python assertions to the native fixture outputs. Notable literals include:
- `Test that lldb can create a skinny corefile, and load all available libraries correctly.`
- `a.out`
- `a.out.dSYM`
- `libto-be-removed.dylib`
- `libto-be-removed.dylib.dSYM`
- `process.core`
- `dsym-for-uuid.sh`
- `hide.noindex`
- `hide.noindex/a.out`
- `hide.noindex/a.out.dSYM`
- `LLDB_APPLE_DSYMFORUUID_EXECUTABLE`
- `UUID: ([-0-9a-fA-F]+) \(([^\(]+)\) .*`
- `utf-8`
- `Could not get uuid of built a.out`

## Risks
The test is sensitive to Darwin-only services, exact architecture availability, debugserver behavior, codesigning, dSYM/core-file discovery, and LLDB command-output formatting. Skip decorators reduce false failures, but changes to command text, register names, Mach-O load-command interpretation, or platform version reporting can break the assertions even when the fixture still builds.

## Test and Build Signals
Build and execution are signaled through `self.build()`, `runCmd`, SB API state checks, and `expect` assertions in this file. Passing evidence is usually a successful build plus expected command output or SB object state; failure modes include skipped decorators, failed launch/attach/core load, missing modules, unexpected stop reason, or mismatched textual output.
