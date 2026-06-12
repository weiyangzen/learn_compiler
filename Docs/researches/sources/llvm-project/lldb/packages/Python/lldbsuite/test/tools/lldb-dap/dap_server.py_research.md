# Research: sources/llvm-project/lldb/packages/Python/lldbsuite/test/tools/lldb-dap/dap_server.py

## Purpose

`dap_server.py` is the LLDB test suite's Debug Adapter Protocol client and command-line harness for testing `lldb-dap`. It can launch or connect to an adapter, send DAP requests, read events/responses asynchronously, maintain session state, replay packet logs, and expose typed helpers for common DAP operations.

## Important APIs and Data Structures

- TypedDict protocol shapes: `Event`, `Request`, `Response`, `Source`, `Breakpoint`, and `ReplayMods`.
- Exceptions: `NotSupportedError`, `RequestError`, `DebugAdapterError`, and `DebugAdapterProcessError`.
- `Log` records sent/received protocol messages and can load adapter logs.
- `DebugCommunication` owns packet encoding/decoding, receive-thread coordination, state tracking, event handling, request helpers, replay logic, and output collection.
- `DebugAdapterServer` launches `lldb-dap` or connects over `connection://` or `unix-connect://`, then wires adapter pipes or sockets into `DebugCommunication`.
- CLI helpers `attach_options_specified`, `run_adapter`, and `main` provide a standalone test/replay tool.

## Control Flow

Construction starts a receive thread that decodes `Content-Length` framed JSON packets and appends them to a condition-protected queue. Synchronous request helpers call `send_packet`, wait for the matching response sequence through `_recv_packet`, and update internal state as events are processed in order. Event handling accumulates output, capabilities, breakpoint verification, process status, stop reasons, focused thread, and progress events. Launch or attach sends a request asynchronously; later configuration and wait helpers collect initialized, stopped, exited, terminated, invalidated, memory, module, and breakpoint events.

## Dependencies

The module depends on standard Python networking, process, threading, JSON, logging, argparse, and typing libraries. It depends on `lldb-dap` behavior, DAP framing, optional sockets, and `lldbtest.Base.spawnSubprocess`-compatible spawn helpers for `runInTerminal` reverse requests.

## Integration Points

This file is the protocol layer used by `lldbdap_testcase.py` and individual lldb-dap tests. It bridges test assertions to adapter requests such as `initialize`, `launch`, `attach`, `setBreakpoints`, `threads`, `stackTrace`, `variables`, `evaluate`, stepping, memory access, modules, source, and LLDB-specific custom requests. It also allows log replay for reproducing adapter sessions.

## Risks

The implementation is concurrency-sensitive: state must only be updated while processing receive packets, and callers must not call `_recv_packet` from the receive thread. Timeouts and `EVENT_QUIET_PERIOD` are heuristic, especially under ASAN. Reverse requests assume a configured spawn helper for `runInTerminal`. There is a visible type annotation typo, `Optional[stintr]`, in `DebugAdapterServer.__init__`; postponed annotations avoid immediate evaluation, but static tooling may flag it. The CLI `run_adapter` sends `configurationDone` before launch/attach, which differs from the usual test-base sequence and should be treated as harness-specific behavior.

## Test/Build Signals

Signals include successful DAP initialize/launch/attach handshakes, matching request/response sequence validation, expected stopped/exited events, verified breakpoint tracking, collected output categories, and clean adapter termination. Failures surface as `RequestError`, `TimeoutError`, `EOFError`, malformed packet errors, unsupported capability errors, or nonzero adapter exit status.
