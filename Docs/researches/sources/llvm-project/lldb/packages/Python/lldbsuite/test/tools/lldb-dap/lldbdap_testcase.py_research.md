# Research: sources/llvm-project/lldb/packages/Python/lldbsuite/test/tools/lldb-dap/lldbdap_testcase.py

## Purpose

`lldbdap_testcase.py` defines `DAPTestCaseBase`, the common unittest base for LLDB's `lldb-dap` tests. It wraps `dap_server.DebugAdapterServer` with build, launch, attach, breakpoint, stepping, variable, memory, output, and assertion helpers.

## Important APIs and Data Structures

- `DAPTestCaseBase` extends `TestBase`, sets `NO_DEBUG_INFO_TESTCASE`, and uses `dap_server.DEFAULT_TIMEOUT`.
- Adapter setup helpers: `create_debug_adapter`, `build_and_create_debug_adapter`, and `build_and_create_debug_adapter_for_attach`.
- Breakpoint helpers: `set_source_breakpoints`, `set_source_breakpoints_assembly`, `set_function_breakpoints`, and `wait_for_breakpoints_to_resolve`.
- Verification helpers: `verify_breakpoint_hit`, `verify_all_breakpoints_hit`, `verify_stop_exception_info`, `verify_stop_on_entry`, `verify_process_exited`, and capability assertions.
- Debug operation helpers: `launch`, `attach`, `launch_and_configurationDone`, `attach_and_configurationDone`, stepping/continue methods, stack/source queries, variable setters, output collectors, disassembly, and memory writing.

## Control Flow

Each test creates an adapter process with a unique log file and teardown cleanup. Launch and attach helpers initialize the adapter, send the launch or attach request, register teardown disconnection, and optionally complete configuration after the `initialized` event. Breakpoint helpers send DAP requests and optionally wait for verification events. Continue/step helpers send the protocol request and wait for stopped/exited events. Variable and memory writes additionally expect invalidated and memory events when successful.

## Dependencies

The file imports `dap_server`, `Source`, `Response`, `skipIf`, `TestBase`, `lldbplatformutil`, `lldbgdbserverutils`, `base64`, `uuid`, `time`, `os`, and typing helpers. It depends on `self.lldbDAPExec`, LLDB test build helpers, and the DAP protocol wrapper in `dap_server.py`.

## Integration Points

This class is the main interface between individual lldb-dap Python tests and the adapter client. It also integrates with LLDB's test build system, teardown hook system, platform utility lookup for `lldb-server`/`debugserver`, and bot-specific skip policy for Windows on Arm.

## Risks

Many helpers assume specific DAP event ordering and body fields. Breakpoint IDs must be integers; tests passing strings will raise `TypeError`. Cleanup sends disconnect and terminates the adapter, so tests that intentionally keep sessions alive must disable automatic disconnect carefully. `writeMemory` converts integers to little-endian bytes; zero or negative values need caller awareness.

## Test/Build Signals

Expected signals include generated `*-dap.log` files, successful adapter creation, breakpoint verification, stopped events with matching hit IDs or exception details, successful configurationDone, clean process exit, and invalidated/memory events after writes. Platform-server lookup failures disconnect the session and fail with a missing tool assertion.
