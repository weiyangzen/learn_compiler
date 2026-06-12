# Research: sources/llvm-project/lldb/test/API/macosx/simulator/TestSimulatorPlatform.py

## Purpose
This Python test harness validates the `simulator` Darwin LLDB behavior through `TestSimulatorPlatformLaunching(TestBase)`. It drives the LLDB test framework, builds the local fixture when needed, and asserts debugger-visible state such as images, breakpoints, registers, stop reasons, core files, or launch behavior for this scenario.

## Important APIs/Data Structures
- `TestSimulatorPlatformLaunching(TestBase)`
- `check_load_commands(self, expected_load_command)`
- `check_debugserver(self, log, expected_platform, expected_version)`
- `test_ios(self)`
- `test_tvos(self)`
- `test_watchos_i386(self)`
- `test_watchos_armv7k(self)`
- `test_lc_version_min_macosx(self)`
- `test_lc_version_min_iphoneos(self)`
- `test_ios_backdeploy_x86(self)`
- `test_ios_backdeploy_apple_silicon(self)`
- `test_lc_version_min_tvos(self)`

## Control Flow
The test flow is organized around decorators and `TestBase` methods. Decorators gate execution to relevant hosts, architectures, compiler versions, simulator families, or debug-info modes. The methods then call build helpers, create or launch targets, set breakpoints or settings, perform debugger actions, and finish with `expect` or SB API assertions. Key methods/commands seen here:
- `self.build(`
- `self.expect("log enable gdb-remote packets -f " + log)`
- `lldbutil.run_to_source_breakpoint(`
- `self.expect("image list -b -t", patterns=[r"a\.out " + triple_re])`
- `self.expect(`

## Dependencies
- `import lldb`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test.decorators import *`
- `import lldbsuite.test.lldbutil as lldbutil`
- `import json`
- `@skipIfAsan`
- `@skipUnlessDarwin`
- `@skipIfDarwinEmbedded`
- `@apple_simulator_test("iphone")`
- `@apple_simulator_test("appletv")`
- `@apple_simulator_test("watch")`
- `@skipIfDarwin # rdar://problem/64552748`
- `@skipIf(archs=["arm64", "arm64e"])`
- `@skipIf(archs=["i386", "x86_64"])`

## Integration Points
Integrates with LLDB's API test runner, `Makefile.rules`, the companion files in `simulator`, and Darwin-specific debugserver/Mach-O facilities. Command strings and SB API calls connect the Python assertions to the native fixture outputs. Notable literals include:
- `sanity check the built binary for the expected number of load commands`
- `scan the debugserver packet log`
- `Test running an iOS simulator binary`
- `iphone`
- `Test running an tvOS simulator binary`
- `appletv`
- `Test running a 32-bit watchOS simulator binary`
- `watch`
- `Test running a back-deploying non-simulator MacOS X binary`
- `Test running a back-deploying iOS simulator binary with a legacy iOS load command`
- `Test running a back-deploying iOS simulator binary`
- `Test running a back-deploying tvOS simulator binary`
- `Test running a back-deploying watchOS simulator binary`
- `utf-8`

## Risks
The test is sensitive to Darwin-only services, exact architecture availability, debugserver behavior, codesigning, dSYM/core-file discovery, and LLDB command-output formatting. Skip decorators reduce false failures, but changes to command text, register names, Mach-O load-command interpretation, or platform version reporting can break the assertions even when the fixture still builds.

## Test and Build Signals
Build and execution are signaled through `self.build()`, `runCmd`, SB API state checks, and `expect` assertions in this file. Passing evidence is usually a successful build plus expected command output or SB object state; failure modes include skipped decorators, failed launch/attach/core load, missing modules, unexpected stop reason, or mismatched textual output.
