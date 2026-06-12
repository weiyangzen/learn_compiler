# Research: sources/llvm-project/lldb/packages/Python/lldbsuite/test/concurrent_base.py

## Purpose
`concurrent_base.py` defines a reusable base test for stressing LLDB behavior when multiple inferior threads concurrently trigger breakpoints, watchpoints, signals, or crashes.

## Important APIs/Data Structures
`ConcurrentEventsBase(TestBase)` sets `NO_DEBUG_INFO_TESTCASE = True` and provides `setUp`, `describe_threads`, `add_breakpoint`, `inferior_done`, `count_signaled_threads`, and `do_thread_actions`. It stores target/process/breakpoint/watchpoint state on `self` while driving an inferior built from `main.cpp`.

## Control Flow
`do_thread_actions` loads `a.out`, sets setup and finish breakpoints, optionally sets event breakpoints/watchpoints, runs to setup, writes event-count locals with `expr`, continues while accumulating signal/crash counts, then verifies expected breakpoint/watchpoint/signal counts or handles expected crashes.

## Dependencies
It imports `lldb`, all decorators, all `lldbtest` names, and `lldbutil`. It relies on LLDB SB API objects, test command helpers, and source markers in `main.cpp`.

## Integration Points
Concrete concurrent-event tests subclass this base and pass different event counts. It integrates with the LLDB test runner, build artifact lookup, breakpoint/watchpoint commands, process/thread inspection, and `lldbutil` helpers.

## Risks
Concurrency timing can make assertions sensitive to platform scheduling and pthread implementation details. The code compensates by filtering user-code frames near completion, but event ordering and stop coalescing can still vary. Watchpoint semantics require write-style watchpoints to count same-value writes.

## Test/Build Signals
Signals are the test assertions: expected thread count after spawning, setup/finish breakpoint hits, signal count, crash count, watchpoint hit count, and final exited state. Failures include missing source markers, inability to set watchpoints, unexpected crash state, or mismatched event counts.
