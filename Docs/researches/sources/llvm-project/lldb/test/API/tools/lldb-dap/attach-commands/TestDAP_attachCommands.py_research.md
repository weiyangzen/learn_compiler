# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/attach-commands/TestDAP_attachCommands.py

## Purpose
- Carries the LLDB API test described by its module docstring: "Test lldb-dap attach commands"
- The file exercises lldb-dap behavior through the DAP test harness rather than the raw command-line driver.

## Important APIs/Data Structures
- `TestDAP_attachCommands` derives from `lldbdap_testcase.DAPTestCaseBase` and defines test entry points `test_commands`, `test_attach_command_process_failures`, `test_terminate_commands`.
- Important API calls and harness hooks seen in the file include `self.build_and_create_debug_adapter_for_attach`, `self.attach`, `self.dap_server.wait_for_initialized`, `self.continue_to_breakpoints`, `self.dap_server.request_pause`, `self.dap_server.wait_for_stopped`, `self.continue_to_exit`, `self.attach_and_configurationDone`, `self.dap_server.request_disconnect`.
- Decorators constrain execution or expected outcomes: `skipIfNetBSD`.

## Control Flow
- The LLDB test runner instantiates the `TestBase`/DAP-derived class, applies skip/xfail decorators, runs any `setUp` helper, builds the local fixture, then executes each `test_*` method as an independent scenario.
- Runtime flow depends on launching or attaching to an inferior, stopping at a breakpoint/watchpoint/event, and validating state through SB API or DAP responses before continuing or exiting.

## Dependencies
- Imports: `from lldbsuite.test.decorators`, `from lldbsuite.test.lldbtest`, `from lldbsuite.test`, `lldbdap_testcase`, `time`.
- Normally built by the LLDB test suite from fixtures in `sources/llvm-project/lldb/test/API/tools/lldb-dap/attach-commands` and shared `Makefile.rules` infrastructure where present.

## Integration Points
- Integrates with LLDB public Python APIs (`SBDebugger`, `SBTarget`, `SBProcess`, `SBThread`, `SBFrame`, `SBValue`, `SBBreakpoint`, `SBWatchpoint`, or related handles as used by the calls above).
- Integrates with the lldb-dap test harness by issuing DAP initialize/launch/attach/breakpoint/control requests and reading protocol responses/events.
- Uses `lldbutil` helpers for common launch, breakpoint, file, formatter, or stopped-thread operations.

## Risks
- Platform decorators indicate known portability boundaries; removing or changing them can expose unsupported OS, architecture, debug-info, or runtime behavior.
- Timing, process scheduling, pseudo-terminal, or timeout behavior can make this test sensitive under slow or remote builders.

## Test and Build Signals
- Test runner signal is the listed `test_*` methods: `test_commands`, `test_attach_command_process_failures`, `test_terminate_commands`.
- Build signal is a successful LLDB API test-suite build of the local fixture before launch/attach.
- Assertions look for scenario-specific strings or state such as `Test lldb-dap attach commands`, `process launch --stop-at-entry`, `target list`, `image dump sections a.out`, `help process trace`, `frame variable`.
