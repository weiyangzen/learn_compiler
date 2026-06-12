# Research: sources/llvm-project/lldb/test/API/macosx/rosetta/TestRosetta.py

## Purpose
This Python test harness validates the `rosetta` Darwin LLDB behavior through `TestRosetta(TestBase)`. It drives the LLDB test framework, builds the local fixture when needed, and asserts debugger-visible state such as images, breakpoints, registers, stop reasons, core files, or launch behavior for this scenario.

## Important APIs/Data Structures
- `TestRosetta(TestBase)`
- `test_rosetta(self)`
- `get_os_version()`
- `rosetta_debugserver_installed()`
- `has_rosetta_shared_cache(os_version)`
- `self.build`
- `self.getArchitecture`
- `self.main_source_file`
- `lldb.SBFileSpec`
- `self.dbg.GetBroadcaster`
- `lldbutil.start_listening_from`
- `lldb.SBDebugger.eBroadcastBitWarning`

## Control Flow
The test flow is organized around decorators and `TestBase` methods. Decorators gate execution to relevant hosts, architectures, compiler versions, simulator families, or debug-info modes. The methods then call build helpers, create or launch targets, set breakpoints or settings, perform debugger actions, and finish with `expect` or SB API assertions. Key methods/commands seen here:
- `self.build(`
- `target, process, thread, bkpt = lldbutil.run_to_source_breakpoint(`
- `self.runCmd("image list")`
- `self.runCmd("target list")`
- `self.runCmd("platform shell ls ~/Library/Developer/Xcode")`
- `self.runCmd(`
- `self.runCmd("process plugin packet send jGetSharedCacheInfo:{}")`

## Dependencies
- `import re`
- `import lldb`
- `import lldbsuite.test.lldbutil as lldbutil`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test import configuration`
- `from os.path import exists`
- `@skipUnlessAppleSilicon`
- `@skipIfLLVMTargetMissing("X86")`
- `@skipIfDarwinEmbedded`

## Integration Points
Integrates with LLDB's API test runner, `Makefile.rules`, the companion files in `rosetta`, and Darwin-specific debugserver/Mach-O facilities. Command strings and SB API calls connect the Python assertions to the native fixture outputs. Notable literals include:
- `kern\.osversion: (\w+)`
- `/Library/Apple/usr/libexec/oah/debugserver`
- `Library`
- `Developer`
- `Xcode`
- `macOS DeviceSupport`
- `There can be many tests in a test case - describe this test here.`
- `X86`
- `utf-8`
- `main.c`
- `Set a breakpoint here`
- `TRIPLE`
- `image list`
- `target list`

## Risks
The test is sensitive to Darwin-only services, exact architecture availability, debugserver behavior, codesigning, dSYM/core-file discovery, and LLDB command-output formatting. Skip decorators reduce false failures, but changes to command text, register names, Mach-O load-command interpretation, or platform version reporting can break the assertions even when the fixture still builds.

## Test and Build Signals
Build and execution are signaled through `self.build()`, `runCmd`, SB API state checks, and `expect` assertions in this file. Passing evidence is usually a successful build plus expected command output or SB object state; failure modes include skipped decorators, failed launch/attach/core load, missing modules, unexpected stop reason, or mismatched textual output.
