# Research: sources/llvm-project/lldb/test/API/macosx/ignore_exceptions/TestIgnoredExceptions.py

## Purpose
This Python test harness validates the `ignore_exceptions` Darwin LLDB behavior through `TestDarwinSignalHandlers(TestBase)`. It drives the LLDB test framework, builds the local fixture when needed, and asserts debugger-visible state such as images, breakpoints, registers, stop reasons, core files, or launch behavior for this scenario.

## Important APIs/Data Structures
- `TestDarwinSignalHandlers(TestBase)`
- `test_ignored_thread(self)`
- `suspended_thread_test(self)`
- `self.build`
- `self.main_source_file`
- `lldb.SBFileSpec`
- `self.suspended_thread_test`
- `self.match`
- `self.runCmd`
- `lldbutil.run_to_source_breakpoint`
- `target.BreakpointCreateBySourceRegex`
- `self.assertEqual`

## Control Flow
The test flow is organized around decorators and `TestBase` methods. Decorators gate execution to relevant hosts, architectures, compiler versions, simulator families, or debug-info modes. The methods then call build helpers, create or launch targets, set breakpoints or settings, perform debugger actions, and finish with `expect` or SB API assertions. Key methods/commands seen here:
- `self.build()`
- `"settings set platform.plugin.darwin.ignored-exceptions EXC_BAD_AXESS",`
- `"settings set platform.plugin.darwin.ignored-exceptions EXC_BREAKPOINT",`
- `"settings set platform.plugin.darwin.ignored-exceptions EXC_SOFT_SIGNAL",`
- `self.runCmd(`
- "settings set platform.plugin.darwin.ignored-exceptions EXC_BAD_ACCESS|EXC_BAD_INSTRUCTION|EXC_ARITHMETIC|EXC_RESOURCE|EXC_GUARD|EXC_SYSCALL"
- `(target, process, thread, bkpt) = lldbutil.run_to_source_breakpoint(`
- `sig_bkpt = target.BreakpointCreateBySourceRegex(`
- `return_bkpt = target.BreakpointCreateBySourceRegex(`

## Dependencies
- `import lldb`
- `from lldbsuite.test.decorators import *`
- `import lldbsuite.test.lldbutil as lldbutil`
- `from lldbsuite.test.lldbtest import *`
- `@skipUnlessDarwin`

## Integration Points
Integrates with LLDB's API test runner, `Makefile.rules`, the companion files in `ignore_exceptions`, and Darwin-specific debugserver/Mach-O facilities. Command strings and SB API calls connect the Python assertions to the native fixture outputs. Notable literals include:
- `main.c`
- `settings set platform.plugin.darwin.ignored-exceptions EXC_BAD_AXESS`
- `EXC_BAD_AXESS`
- `settings set platform.plugin.darwin.ignored-exceptions EXC_BREAKPOINT`
- `EXC_BREAKPOINT`
- `settings set platform.plugin.darwin.ignored-exceptions EXC_SOFT_SIGNAL`
- `EXC_SOFT_SIGNAL`
- `Stop here to get things going`
- `stop here in the signal handler`
- `Found sig handler breakpoint`
- `Break here to make sure we got past the signal handler`
- `Found return breakpoint`
- `Stopped after continue to SIGBUS`
- `Got a SIGBUS`

## Risks
The test is sensitive to Darwin-only services, exact architecture availability, debugserver behavior, codesigning, dSYM/core-file discovery, and LLDB command-output formatting. Skip decorators reduce false failures, but changes to command text, register names, Mach-O load-command interpretation, or platform version reporting can break the assertions even when the fixture still builds.

## Test and Build Signals
Build and execution are signaled through `self.build()`, `runCmd`, SB API state checks, and `expect` assertions in this file. Passing evidence is usually a successful build plus expected command output or SB object state; failure modes include skipped decorators, failed launch/attach/core load, missing modules, unexpected stop reason, or mismatched textual output.
