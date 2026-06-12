# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/breakpoint-assembly/TestDAP_breakpointAssembly.py

## Purpose
- Carries the LLDB API test described by its module docstring: "Test lldb-dap setBreakpoints request in assembly source references."
- The file exercises lldb-dap behavior through the DAP test harness rather than the raw command-line driver.

## Important APIs/Data Structures
- `TestDAP_setBreakpointsAssembly` derives from `lldbdap_testcase.DAPTestCaseBase` and defines test entry points `test_can_break_in_source_references`, `test_break_on_invalid_source_reference`, `test_persistent_assembly_breakpoint`.
- Important API calls and harness hooks seen in the file include `self.build_and_launch`, `self.continue_to_breakpoints`, `self.continue_to_exit`, `self.dap_server.request_setBreakpoints`, `self.build`, `Source.build`, `self.dap_server.request_initialize`, `self.dap_server.request_launch`, `self.dap_server.wait_for_event`, `self.dap_server.request_disconnect`, `self.dap_server.terminate`.
- Decorators constrain execution or expected outcomes: `skipIfWindows`.

## Control Flow
- The LLDB test runner instantiates the `TestBase`/DAP-derived class, applies skip/xfail decorators, runs any `setUp` helper, builds the local fixture, then executes each `test_*` method as an independent scenario.
- Runtime flow depends on launching or attaching to an inferior, stopping at a breakpoint/watchpoint/event, and validating state through SB API or DAP responses before continuing or exiting.

## Dependencies
- Imports: `from lldbsuite.test.decorators`, `from dap_server`, `lldbdap_testcase`.
- Normally built by the LLDB test suite from fixtures in `sources/llvm-project/lldb/test/API/tools/lldb-dap/breakpoint-assembly` and shared `Makefile.rules` infrastructure where present.

## Integration Points
- Integrates with LLDB public Python APIs (`SBDebugger`, `SBTarget`, `SBProcess`, `SBThread`, `SBFrame`, `SBValue`, `SBBreakpoint`, `SBWatchpoint`, or related handles as used by the calls above).
- Integrates with the lldb-dap test harness by issuing DAP initialize/launch/attach/breakpoint/control requests and reading protocol responses/events.

## Risks
- Platform decorators indicate known portability boundaries; removing or changing them can expose unsupported OS, architecture, debug-info, or runtime behavior.
- Timing, process scheduling, pseudo-terminal, or timeout behavior can make this test sensitive under slow or remote builders.

## Test and Build Signals
- Test runner signal is the listed `test_*` methods: `test_can_break_in_source_references`, `test_break_on_invalid_source_reference`, `test_persistent_assembly_breakpoint`.
- Build signal is a successful LLDB API test-suite build of the local fixture before launch/attach.
- Assertions look for scenario-specific strings or state such as `Test lldb-dap setBreakpoints request in assembly source references.`, `Tests hitting assembly source breakpoints`, `Tests that assembly breakpoints are working persistently across sessions`, `sourceReference`, `Expected assembly source frame`, `breakpoints`.
