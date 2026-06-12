# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/attach/TestDAP_attach.py

## Purpose
- Carries the LLDB API test described by its module docstring: "Test lldb-dap attach request"
- The file exercises lldb-dap behavior through the DAP test harness rather than the raw command-line driver.

## Important APIs/Data Structures
- `TestDAP_attach` derives from `lldbdap_testcase.DAPTestCaseBase` and defines test entry points `test_by_pid`, `test_by_name`, `test_by_name_waitFor`, `test_by_partial_name_waitFor`, `test_attach_with_missing_session_debugger`, `test_attach_with_invalid_session`; helper/setup methods include `spawn`, `spawn_and_wait`, `continue_and_verify_pid`.
- Important API calls and harness hooks seen in the file include `self.build_and_create_debug_adapter_for_attach`, `self.attach`, `lldbutil.append_to_process_working_directory`, `lldbutil.wait_for_file_on_target`, `self.build_and_create_debug_adapter`, `self.dap_server.receive_response`, `self.attach_and_configurationDone`.
- Decorators constrain execution or expected outcomes: `expectedFailureWindows`, `skipIf(oslist=['linux'], archs=['arm$'])`.

## Control Flow
- The LLDB test runner instantiates the `TestBase`/DAP-derived class, applies skip/xfail decorators, runs any `setUp` helper, builds the local fixture, then executes each `test_*` method as an independent scenario.
- Runtime flow depends on launching or attaching to an inferior, stopping at a breakpoint/watchpoint/event, and validating state through SB API or DAP responses before continuing or exiting.

## Dependencies
- Imports: `from lldbsuite.test.decorators`, `from lldbsuite.test.lldbtest`, `from lldbsuite.test`, `lldbdap_testcase`, `os`, `subprocess`, `threading`, `time`.
- Normally built by the LLDB test suite from fixtures in `sources/llvm-project/lldb/test/API/tools/lldb-dap/attach` and shared `Makefile.rules` infrastructure where present.

## Integration Points
- Integrates with LLDB public Python APIs (`SBDebugger`, `SBTarget`, `SBProcess`, `SBThread`, `SBFrame`, `SBValue`, `SBBreakpoint`, `SBWatchpoint`, or related handles as used by the calls above).
- Integrates with the lldb-dap test harness by issuing DAP initialize/launch/attach/breakpoint/control requests and reading protocol responses/events.
- Uses `lldbutil` helpers for common launch, breakpoint, file, formatter, or stopped-thread operations.

## Risks
- Platform decorators indicate known portability boundaries; removing or changing them can expose unsupported OS, architecture, debug-info, or runtime behavior.
- Timing, process scheduling, pseudo-terminal, or timeout behavior can make this test sensitive under slow or remote builders.

## Test and Build Signals
- Test runner signal is the listed `test_*` methods: `test_by_pid`, `test_by_name`, `test_by_name_waitFor`, `test_by_partial_name_waitFor`, `test_attach_with_missing_session_debugger`, `test_attach_with_invalid_session`.
- Build signal is a successful LLDB API test-suite build of the local fixture before launch/attach.
- Assertions look for scenario-specific strings or state such as `Test lldb-dap attach request`, `Tests attaching to a process by process ID.`, `Tests attaching to a process by process name.`, `Tests waiting for, and attaching to a process by process name that doesn't exist yet.`, `targetId`, `missing value at arguments.session.debuggerId`.
