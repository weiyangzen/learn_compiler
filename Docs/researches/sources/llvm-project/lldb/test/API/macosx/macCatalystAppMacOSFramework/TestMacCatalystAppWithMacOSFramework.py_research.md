# Research: sources/llvm-project/lldb/test/API/macosx/macCatalystAppMacOSFramework/TestMacCatalystAppWithMacOSFramework.py

## Purpose
This Python test harness validates the `macCatalystAppMacOSFramework` Darwin LLDB behavior through `TestMacCatalystAppWithMacOSFramework(TestBase)`. It drives the LLDB test framework, builds the local fixture when needed, and asserts debugger-visible state such as images, breakpoints, registers, stop reasons, core files, or launch behavior for this scenario.

## Important APIs/Data Structures
- `TestMacCatalystAppWithMacOSFramework(TestBase)`
- `test(self)`
- `check_debugserver(self, log)`
- `self.build`
- `self.getBuildArtifact`
- `self.expect`
- `lldbutil.run_to_source_breakpoint`
- `lldb.SBFileSpec`
- `self.getArchitecture`
- `self.check_debugserver`
- `lldbutil.packetlog_get_process_info`
- `self.assertIn`

## Control Flow
The test flow is organized around decorators and `TestBase` methods. Decorators gate execution to relevant hosts, architectures, compiler versions, simulator families, or debug-info modes. The methods then call build helpers, create or launch targets, set breakpoints or settings, perform debugger actions, and finish with `expect` or SB API assertions. Key methods/commands seen here:
- `self.build()`
- `self.expect("log enable gdb-remote packets -f " + log)`
- `lldbutil.run_to_source_breakpoint(self, "break here", lldb.SBFileSpec("main.c"))`
- `self.expect(`
- `"image list -t -b",`
- `self.expect("fr v s", "Hello macCatalyst")`
- `self.expect("expression s", "Hello macCatalyst")`

## Dependencies
- `import lldb`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test.decorators import *`
- `import lldbsuite.test.lldbutil as lldbutil`
- `import os`
- `@skipIf(macos_version=["<", "10.15"])`
- `@skipUnlessDarwin`
- `@skipIfDarwinEmbedded`
- `@expectedFailureAll(bugnumber="rdar://problem/54986190>")`

## Integration Points
Integrates with LLDB's API test runner, `Makefile.rules`, the companion files in `macCatalystAppMacOSFramework`, and Darwin-specific debugserver/Mach-O facilities. Command strings and SB API calls connect the Python assertions to the native fixture outputs. Notable literals include:
- `Test the x86_64-apple-ios-macabi target linked against a macos dylib`
- `scan the debugserver packet log`
- `packets.log`
- `break here`
- `image list -t -b`
- `fr v s`
- `Hello macCatalyst`
- `expression s`
- `rdar://problem/54986190>`
- `ostype`
- `maccatalyst`
- `images`
- `macosx`
- `log enable gdb-remote packets -f`

## Risks
The test is sensitive to Darwin-only services, exact architecture availability, debugserver behavior, codesigning, dSYM/core-file discovery, and LLDB command-output formatting. Skip decorators reduce false failures, but changes to command text, register names, Mach-O load-command interpretation, or platform version reporting can break the assertions even when the fixture still builds.

## Test and Build Signals
Build and execution are signaled through `self.build()`, `runCmd`, SB API state checks, and `expect` assertions in this file. Passing evidence is usually a successful build plus expected command output or SB object state; failure modes include skipped decorators, failed launch/attach/core load, missing modules, unexpected stop reason, or mismatched textual output.
