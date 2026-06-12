# Research: sources/llvm-project/lldb/test/API/macosx/load-kext/TestLoadKext.py

## Purpose
This Python test harness validates the `load-kext` Darwin LLDB behavior through `LoadKextTestCase(TestBase)`. It drives the LLDB test framework, builds the local fixture when needed, and asserts debugger-visible state such as images, breakpoints, registers, stop reasons, core files, or launch behavior for this scenario.

## Important APIs/Data Structures
- `LoadKextTestCase(TestBase)`
- `test_load_kext(self)`
- `self.yaml2obj`
- `self.getBuildArtifact`
- `self.dbg.CreateTarget`
- `self.assertTrue`
- `target.IsValid`
- `self.assertEqual`
- `target.GetNumModules`
- `target.GetModuleAtIndex`

## Control Flow
The test flow is organized around decorators and `TestBase` methods. Decorators gate execution to relevant hosts, architectures, compiler versions, simulator families, or debug-info modes. The methods then call build helpers, create or launch targets, set breakpoints or settings, perform debugger actions, and finish with `expect` or SB API assertions. Key methods/commands seen here:
- `target = self.dbg.CreateTarget(self.getBuildArtifact("mykext"))`

## Dependencies
- `import lldb`
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test import lldbutil`

## Integration Points
Integrates with LLDB's API test runner, `Makefile.rules`, the companion files in `load-kext`, and Darwin-specific debugserver/Mach-O facilities. Command strings and SB API calls connect the Python assertions to the native fixture outputs. Notable literals include:
- `Test loading of a kext binary.`
- `Test that lldb can load a kext binary.`
- `mykext.yaml`
- `mykext`

## Risks
The test is sensitive to Darwin-only services, exact architecture availability, debugserver behavior, codesigning, dSYM/core-file discovery, and LLDB command-output formatting. Skip decorators reduce false failures, but changes to command text, register names, Mach-O load-command interpretation, or platform version reporting can break the assertions even when the fixture still builds.

## Test and Build Signals
Build and execution are signaled through `self.build()`, `runCmd`, SB API state checks, and `expect` assertions in this file. Passing evidence is usually a successful build plus expected command output or SB object state; failure modes include skipped decorators, failed launch/attach/core load, missing modules, unexpected stop reason, or mismatched textual output.
