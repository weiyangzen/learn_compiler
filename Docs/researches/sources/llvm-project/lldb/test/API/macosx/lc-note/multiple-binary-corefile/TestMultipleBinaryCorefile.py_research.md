# Research: sources/llvm-project/lldb/test/API/macosx/lc-note/multiple-binary-corefile/TestMultipleBinaryCorefile.py

## Purpose
This Python test harness validates the `lc-note/multiple-binary-corefile` Darwin LLDB behavior through `TestMultipleBinaryCorefile(TestBase)`. It drives the LLDB test framework, builds the local fixture when needed, and asserts debugger-visible state such as images, breakpoints, registers, stop reasons, core files, or launch behavior for this scenario.

## Important APIs/Data Structures
- `TestMultipleBinaryCorefile(TestBase)`
- `initial_setup(self)`
- `load_corefile_and_test(self)`
- `test_corefile_binaries_dsymforuuid(self)`
- `test_corefile_binaries_preloaded(self)`
- `self.build`
- `self.aout_exe_basename`
- `self.libone_exe_basename`
- `self.libtwo_exe_basename`
- `self.aout_exe`
- `self.getBuildArtifact`
- `self.aout_slide`

## Control Flow
The test flow is organized around decorators and `TestBase` methods. Decorators gate execution to relevant hosts, architectures, compiler versions, simulator families, or debug-info modes. The methods then call build helpers, create or launch targets, set breakpoints or settings, perform debugger actions, and finish with `expect` or SB API assertions. Key methods/commands seen here:
- `self.build()`
- `target = self.dbg.CreateTarget("")`
- `process = target.LoadCore(self.corefile)`
- `print("image list after loading corefile:")`
- `self.runCmd("image list")`
- `self.runCmd("log enable lldb dyld host")`
- `self.addTearDownHook(lambda: self.runCmd("log disable lldb dyld host"))`
- `self.runCmd("settings set target.load-script-from-symbol-file true")`
- `lambda: self.runCmd(`
- `"settings set target.load-script-from-symbol-file false"`
- `target = self.dbg.CreateTarget(self.aout_exe, "", "", False, lldb.SBError())`
- `print("Global image list, before loading corefile:")`
- `self.runCmd("image list -g")`
- `target = self.dbg.CreateTarget(self.libtwo_exe, "", "", False, lldb.SBError())`

## Dependencies
- `import os`
- `import re`
- `import subprocess`
- `import lldb`
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test import lldbutil`
- `@skipIf(archs=no_match(["x86_64", "arm64", "arm64e", "aarch64"]))`
- `@skipIfRemote`
- `@skipUnlessDarwin`

## Integration Points
Integrates with LLDB's API test runner, `Makefile.rules`, the companion files in `lc-note/multiple-binary-corefile`, and Darwin-specific debugserver/Mach-O facilities. Command strings and SB API calls connect the Python assertions to the native fixture outputs. Notable literals include:
- `Test corefiles with "main bin spec"/"load binary" with only vmaddrs works.`
- `a.out`
- `libone.dylib`
- `libtwo.dylib`
- `multiple-binaries.core`
- `create-multibin-corefile`
- `%s %s %s@%x %s@%x %s@%x`
- `dsym-for-uuid.sh`
- `LLDB_APPLE_DSYMFORUUID_EXECUTABLE`
- `settings set target.load-script-from-symbol-file true`
- `UUID: ([-0-9a-fA-F]+) \(([^\(]+)\) .*`
- `utf-8`
- `Could not get uuid of built libtwo.dylib`
- `Could not get uuid of built a.out`

## Risks
The test is sensitive to Darwin-only services, exact architecture availability, debugserver behavior, codesigning, dSYM/core-file discovery, and LLDB command-output formatting. Skip decorators reduce false failures, but changes to command text, register names, Mach-O load-command interpretation, or platform version reporting can break the assertions even when the fixture still builds.

## Test and Build Signals
Build and execution are signaled through `self.build()`, `runCmd`, SB API state checks, and `expect` assertions in this file. Passing evidence is usually a successful build plus expected command output or SB object state; failure modes include skipped decorators, failed launch/attach/core load, missing modules, unexpected stop reason, or mismatched textual output.
