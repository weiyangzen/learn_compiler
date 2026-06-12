# Research: sources/llvm-project/lldb/test/API/commands/thread/backtrace/TestThreadBacktraceRepeat.py

## Purpose
LLDB API test for `thread backtrace` repeat behavior on one and two stopped threads with bounded frame counts and start offsets.

## Important APIs/Data Structures
Python test/module symbols: TestThreadBacktracePage, test_thread_backtrace_one_thread, setUp, check_one_thread, check_two_threads, test_thread_backtrace_two_threads. LLDB commands exercised include: thread backtrace --count 10 {0}; count=43; repeat command failed: {0}; count=33; thread #{0}; count={0}; thread backtrace --count 10 --start 10 {0} {1}; command succeeded for two threads; repeat command succeeded for two threads.
- LLDB command anchors: `thread backtrace --count 10 {0}`, `count=43`, `repeat command failed: {0}`, `count=33`, `thread #{0}`, `count={0}`, `thread backtrace --count 10 --start 10 {0} {1}`, `command succeeded for two threads`, `repeat command succeeded for two threads`.

## Control Flow
The LLDB test harness builds or loads the fixture, drives debugger commands through `self.expect`, `self.runCmd`, direct SB API calls, or trace helper methods, then checks output substrings, errors, JSON metrics, stop reasons, or API state.

## Dependencies
lldb, lldbsuite.test.decorators, lldbsuite.test.lldbtest, lldbsuite.test.

## Integration Points
Integrated by LLDB dotest discovery as part of LLDB thread backtrace command tests; it depends on adjacent fixtures and shared `lldbsuite`/trace-test helpers rather than standalone execution.

## Risks
- Tests assert exact command substrings, JSON keys, counts, or diagnostics, so LLDB output/schema wording changes require coordinated updates.
- Threaded tests depend on target thread support and scheduler timing.

## Test and Build Signals
- Primary signal is the LLDB API test itself passing under dotest.
- Command assertions cover thread backtrace --count 10 {0}, count=43, repeat command failed: {0}, count=33, thread #{0}, count={0}.
- Decorators encode platform or capability skip/xfail behavior.
