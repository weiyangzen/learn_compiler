# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/server/TestDAP_server.py

## Purpose
Exercises lldb-dap server-mode operation over dynamic TCP listen endpoints and Unix sockets, including repeated client sessions, SIGINT shutdown, and idle connection timeout behavior.

## Important APIs/Data Structures
Classes: `TestDAP_server` extends `lldbdap_testcase.DAPTestCaseBase` with methods `start_server, run_debug_session, test_server_port, test_server_unix_socket, test_server_interrupt, test_connection_timeout_at_server_start, test_connection_timeout_long_debug_session, test_connection_timeout_multiple_sessions`.
Key harness calls: `build`, `continue_to_exit`, `continue_to_next_stop`, `create_debug_adapter`, `get_stdout`, `launch`, `request_disconnect`, `set_source_breakpoints`.
Decorators/constraints: `@skipIfWindows`.

## Control Flow
`start_server` creates a DebugAdapterServer with the requested connection string, registers teardown for the spawned process, and returns the advertised connection. `run_debug_session` reconnects a DAP client, launches `a.out` with a name argument, sets a source breakpoint, runs to it, exits, checks stdout, and disconnects.

## Dependencies
- `lldbdap_testcase`
- `dap_server`
- `lldbsuite.test.decorators`
- `lldbsuite.test.lldbtest`
- `lldb`
- `os` filesystem/process helpers
- `re` regular expression matching

## Integration Points
Integrates with `lldb-dap` through `DAPTestCaseBase`, which launches the adapter, sends DAP requests, receives events, and maps local build artifacts/source paths into protocol assertions.

## Risks
Timing-sensitive timeout tests use short sleeps and can fail on slow or overloaded hosts; Unix socket cleanup assumes the path was created; SIGINT event order is intentionally nondeterministic and waits for both terminated/exited events.

## Test and Build Signals
- Invokes the LLDB test build/launch path for local artifacts.
- Success is determined by unittest-style assertions on protocol responses, events, stdout, or packet captures.
- Decorators encode platform/category expectations for the test runner.
