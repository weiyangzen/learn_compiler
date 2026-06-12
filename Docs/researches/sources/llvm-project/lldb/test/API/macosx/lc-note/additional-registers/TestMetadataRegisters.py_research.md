# Research: sources/llvm-project/lldb/test/API/macosx/lc-note/additional-registers/TestMetadataRegisters.py

## Purpose
This Python test harness validates the `lc-note/additional-registers` Darwin LLDB behavior through `TestMetadataRegisters(TestBase)`. It drives the LLDB test framework, builds the local fixture when needed, and asserts debugger-visible state such as images, breakpoints, registers, stop reasons, core files, or launch behavior for this scenario.

## Important APIs/Data Structures
- `TestMetadataRegisters(TestBase)`
- `test_add_registers_via_metadata(self)`
- `self.build`
- `self.aout_exe`
- `self.getBuildArtifact`
- `lldb.core`
- `lldbutil.run_to_source_breakpoint`
- `lldb.SBFileSpec`
- `self.assertTrue`
- `process.IsValid`
- `self.TraceOn`
- `self.runCmd`

## Control Flow
The test flow is organized around decorators and `TestBase` methods. Decorators gate execution to relevant hosts, architectures, compiler versions, simulator families, or debug-info modes. The methods then call build helpers, create or launch targets, set breakpoints or settings, perform debugger actions, and finish with `expect` or SB API assertions. Key methods/commands seen here:
- `self.build()`
- `(target, process, t, bp) = lldbutil.run_to_source_breakpoint(`
- `self.runCmd("bt")`
- `self.runCmd("reg read -a")`
- `self.runCmd("process save-core " + lldb_corefile)`
- `target = self.dbg.CreateTarget("")`
- `process = target.LoadCore(metadata_corefile)`
- `process = target.LoadCore(bad_metadata1_corefile)`
- `process = target.LoadCore(bad_metadata2_corefile)`

## Dependencies
- `import os`
- `import re`
- `import subprocess`
- `import lldb`
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test import lldbutil`
- `@skipUnlessDarwin`
- `@skipIfRemote`

## Integration Points
Integrates with LLDB's API test runner, `Makefile.rules`, the companion files in `lc-note/additional-registers`, and Darwin-specific debugserver/Mach-O facilities. Command strings and SB API calls connect the Python assertions to the native fixture outputs. Notable literals include:
- `Test that lldb will read additional registers from Mach-O LC_NOTE metadata.`
- `a.out`
- `lldb.core`
- `metadata.core`
- `bad-metadata1.core`
- `bad-metadata2.core`
- `add-lcnote`
- `break here`
- `General Purpose Registers`
- `Special Registers`
- `anotherpc`
- `jar`
- `bar`
- `mar`

## Risks
The test is sensitive to Darwin-only services, exact architecture availability, debugserver behavior, codesigning, dSYM/core-file discovery, and LLDB command-output formatting. Skip decorators reduce false failures, but changes to command text, register names, Mach-O load-command interpretation, or platform version reporting can break the assertions even when the fixture still builds.

## Test and Build Signals
Build and execution are signaled through `self.build()`, `runCmd`, SB API state checks, and `expect` assertions in this file. Passing evidence is usually a successful build plus expected command output or SB object state; failure modes include skipped decorators, failed launch/attach/core load, missing modules, unexpected stop reason, or mismatched textual output.
