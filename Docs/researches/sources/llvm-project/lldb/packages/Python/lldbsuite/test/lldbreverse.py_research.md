# Research: sources/llvm-project/lldb/packages/Python/lldbsuite/test/lldbreverse.py

## Purpose
This module implements a test-only reverse execution proxy on top of `GDBProxyTestBase`. It records enough target state while single-stepping forward to synthesize limited `bc` reverse-continue and `bs` reverse-step packet behavior for LLDB tests.

## Important APIs/Data Structures
- `ThreadSnapshot`, `MemoryBlockSnapshot`, `StateSnapshot`, and `RegisterInfo` are small containers for captured thread register state, memory blocks, complete state snapshots, and register metadata.
- Constants define stack capture windows, memory block size, and breakpoint/watchpoint set indices.
- `ReverseTestBase` tracks `snapshots`, `recording_enabled`, breakpoint sets, PC/SP register info, and general-purpose register metadata.
- `respond(packet)` intercepts gdb-remote packets for reverse support, breakpoint tracking, unsupported packet suppression, and default pass-through.
- Recording APIs: `start_recording()`, `stop_recording()`, `continue_with_recording()`, `capture_snapshot()`, and `restore_snapshot()`.
- Reverse APIs: `reverse_step()`, `reverse_continue()`, `history_boundary_reply()`, and `singlestep_stop_reply()`.
- Parsing and state helpers include `parse_stop_reply()`, `parse_pairs()`, `parse_thread_id()`, `get_current_thread()`, `set_current_thread()`, `ensure_register_info()`, `get_register()`, `get_memory_region_info()`, `read_memory()`, and breakpoint/watchpoint helpers.

## Control Flow
The proxy advertises `ReverseStep+` and `ReverseContinue+` in `qSupported`, normalizes old `c`/`s` packets to `vCont`, tracks breakpoints from `Z`/`z` and `jMultiBreakpoint`, and forwards most other packets to the inner monitor. When recording is enabled and LLDB continues, `continue_with_recording()` repeatedly captures all thread registers and stack-adjacent writable memory, single-steps the inner server, parses the stop reply, stores snapshots, and stops recording on a requested single step or software breakpoint. `bs` pops one snapshot and restores it. `bc` pops snapshots until restoration triggers a breakpoint/watchpoint or the history boundary is reached.

## Dependencies
The file imports `os`, `os.path`, `lldb`, `json`, `re`, `lldbgdbserverutils`, `TestBase`, `gdbclientutils`, and `GDBProxyTestBase`. Runtime behavior depends on the inner debug monitor supporting standard gdb-remote packets for registers, memory, thread lists, memory region info, and breakpoint operations.

## Integration Points
Tests inherit `ReverseTestBase` when they need reverse execution packet support without requiring native reverse debugging in `lldb-server` or `debugserver`. It composes with `GDBProxyTestBase`'s real monitor launch and packet forwarding, while providing LLDB-visible reverse execution features through gdb-remote packet replies.

## Risks
The implementation intentionally snapshots only general-purpose registers and stack-adjacent memory, so target effects outside that model are not reversed. It only supports single-step/continue without signal delivery during recording and expects software-breakpoint stop behavior. Several parser paths are strict and raise `ValueError` on unexpected stop keys, unsupported architectures, old continuation packets with addresses/signals, or malformed breakpoint JSON. `stop_reason_from_mach_exception()` references `value` and `reply` in error paths where they are not local, which can obscure the original unsupported-exception failure.

## Test/Build Signals
Passing tests show successful proxy setup, reverse capability advertisement, state snapshots during forward execution, and correct LLDB-visible stops for reverse-step, reverse-continue, breakpoints, watchpoints, or history boundary. Failures appear as unsupported stop replies, inability to read/restore registers or memory, malformed breakpoint tracking, or unexpected monitor packet responses.
