# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/attach/TestDAP_attachByPortNum.py

## Purpose
- Carries the LLDB API test described by its module docstring: "Test lldb-dap "port" configuration to "attach" request"
- The file exercises lldb-dap behavior through the DAP test harness rather than the raw command-line driver.

## Important APIs/Data Structures
- `TestDAP_attachByPortNum` derives from `lldbdap_testcase.DAPTestCaseBase` and defines test entry points `test_by_port`, `test_fails_if_both_port_and_pid_are_set`, `test_by_invalid_port`, `test_by_illegal_port`; helper/setup methods include `set_and_hit_breakpoint`, `get_debug_server_command_line_args`, `get_debug_server_pipe`.
- Important API calls and harness hooks seen in the file include `self.dap_server.wait_for_stopped`, `self.continue_to_breakpoints`, `self.build_and_create_debug_adapter_for_attach`, `self.attach`, `self.continue_to_exit`, `lldbplatformutil.getPlatform`.
- Decorators constrain execution or expected outcomes: `skipIfWindows`, `skipIfNetBSD`, `skip(bugnumber='https://github.com/llvm/llvm-project/issues/138803')`.

## Control Flow
- The LLDB test runner instantiates the `TestBase`/DAP-derived class, applies skip/xfail decorators, runs any `setUp` helper, builds the local fixture, then executes each `test_*` method as an independent scenario.
- Runtime flow depends on launching or attaching to an inferior, stopping at a breakpoint/watchpoint/event, and validating state through SB API or DAP responses before continuing or exiting.

## Dependencies
- Imports: `from lldbsuite.test.decorators`, `from lldbsuite.test.lldbtest`, `from lldbsuite.test`, `from lldbgdbserverutils`, `lldbdap_testcase`, `lldb`.
- Uses `line_number(...)` markers in adjacent C/C++ fixtures, so comments in those files are part of the test contract.
- Normally built by the LLDB test suite from fixtures in `sources/llvm-project/lldb/test/API/tools/lldb-dap/attach` and shared `Makefile.rules` infrastructure where present.

## Integration Points
- Integrates with LLDB public Python APIs (`SBDebugger`, `SBTarget`, `SBProcess`, `SBThread`, `SBFrame`, `SBValue`, `SBBreakpoint`, `SBWatchpoint`, or related handles as used by the calls above).
- Integrates with the lldb-dap test harness by issuing DAP initialize/launch/attach/breakpoint/control requests and reading protocol responses/events.

## Risks
- Platform decorators indicate known portability boundaries; removing or changing them can expose unsupported OS, architecture, debug-info, or runtime behavior.
- Timing, process scheduling, pseudo-terminal, or timeout behavior can make this test sensitive under slow or remote builders.
- Remote debugging paths depend on QEMU/lldb-server availability, port allocation, and target platform setup.

## Test and Build Signals
- Test runner signal is the listed `test_*` methods: `test_by_port`, `test_fails_if_both_port_and_pid_are_set`, `test_by_invalid_port`, `test_by_illegal_port`.
- Build signal is a successful LLDB API test-suite build of the local fixture before launch/attach.
- Assertions look for scenario-specific strings or state such as `Test lldb-dap "port" configuration to "attach" request`, `Tests attaching to a process by port.`, `Tests attaching to a process by process ID and port number.`, `Tests attaching to a process by invalid port number 0.`, `Tests attaching to a process by illegal/greater port number 65536`, `// breakpoint 1`.
