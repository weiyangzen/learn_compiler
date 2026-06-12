# Research: sources/llvm-project/lldb/test/API/macosx/indirect_symbol/TestIndirectSymbols.py

## Purpose
This Python test harness validates the `indirect_symbol` Darwin LLDB behavior through `TestIndirectFunctions(TestBase)`. It drives the LLDB test framework, builds the local fixture when needed, and asserts debugger-visible state such as images, breakpoints, registers, stop reasons, core files, or launch behavior for this scenario.

## Important APIs/Data Structures
- `TestIndirectFunctions(TestBase)`
- `setUp(self)`
- `test_with_python_api(self)`
- `self.main_source`
- `self.build`
- `self.getBuildArtifact`
- `self.dbg.CreateTarget`
- `self.assertTrue`
- `self.registerSharedLibrariesWithTarget`
- `self.main_source_spec`
- `lldb.SBFileSpec`
- `target.BreakpointCreateBySourceRegex`

## Control Flow
The test flow is organized around decorators and `TestBase` methods. Decorators gate execution to relevant hosts, architectures, compiler versions, simulator families, or debug-info modes. The methods then call build helpers, create or launch targets, set breakpoints or settings, perform debugger actions, and finish with `expect` or SB API assertions. Key methods/commands seen here:
- `self.build()`
- `target = self.dbg.CreateTarget(exe)`
- `break1 = target.BreakpointCreateBySourceRegex(`
- `break2 = target.BreakpointCreateBySourceRegex(`
- `process = target.LaunchSimple(None, None, self.get_process_working_directory())`
- `break_indirect = target.BreakpointCreateByName("call_through_indirect")`
- `break_reexported = target.BreakpointCreateByName("reexport_to_indirect")`

## Dependencies
- `import lldb`
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test import lldbutil`
- `@skipUnlessDarwin`
- `@add_test_categories(["pyapi"])`
- `@skipIf(bugnumber="rdar://120796553")`

## Integration Points
Integrates with LLDB's API test runner, `Makefile.rules`, the companion files in `indirect_symbol`, and Darwin-specific debugserver/Mach-O facilities. Command strings and SB API calls connect the Python assertions to the native fixture outputs. Notable literals include:
- `Test stepping and setting breakpoints in indirect and re-exported symbols.`
- `main.c`
- `a.out`
- `libindirect.dylib`
- `libreexport.dylib`
- `Set breakpoint here to step in indirect.`
- `Set breakpoint here to step in reexported.`
- `call_through_indirect_hidden`
- `Stepped into indirect symbols.`
- `call_through_indirect`
- `Stopped at breakpoint in indirect function.`
- `reexport_to_indirect`
- `Stopped at breakpoint in reexported function target.`
- `pyapi`

## Risks
The test is sensitive to Darwin-only services, exact architecture availability, debugserver behavior, codesigning, dSYM/core-file discovery, and LLDB command-output formatting. Skip decorators reduce false failures, but changes to command text, register names, Mach-O load-command interpretation, or platform version reporting can break the assertions even when the fixture still builds.

## Test and Build Signals
Build and execution are signaled through `self.build()`, `runCmd`, SB API state checks, and `expect` assertions in this file. Passing evidence is usually a successful build plus expected command output or SB object state; failure modes include skipped decorators, failed launch/attach/core load, missing modules, unexpected stop reason, or mismatched textual output.
