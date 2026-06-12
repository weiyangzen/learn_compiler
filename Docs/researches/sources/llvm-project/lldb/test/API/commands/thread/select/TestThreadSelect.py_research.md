# Research: sources/llvm-project/lldb/test/API/commands/thread/select/TestThreadSelect.py

## Purpose
LLDB API test for `thread select` argument validation and selection by thread ID.

## Important APIs/Data Structures
Python test/module symbols: TestCase, test_invalid_arg, test_thread_select_tid. LLDB commands exercised include: thread select 0x1ffffffff; thread select -t 0x1ffffffff; thread select 1 2 3; thread select -t 1234 1; thread select 0xffffffff; thread select -t 0xffffffff; thread select -t %d.
- LLDB command anchors: `thread select 0x1ffffffff`, `thread select -t 0x1ffffffff`, `thread select 1 2 3`, `thread select -t 1234 1`, `thread select 0xffffffff`, `thread select -t 0xffffffff`, `thread select -t %d`.

## Control Flow
The LLDB test harness builds or loads the fixture, drives debugger commands through `self.expect`, `self.runCmd`, direct SB API calls, or trace helper methods, then checks output substrings, errors, JSON metrics, stop reasons, or API state.

## Dependencies
lldb, lldbsuite.test.lldbtest, lldbsuite.test, lldbsuite.test.decorators.

## Integration Points
Integrated by LLDB dotest discovery as part of LLDB thread select command tests; it depends on adjacent fixtures and shared `lldbsuite`/trace-test helpers rather than standalone execution.

## Risks
- Tests assert exact command substrings, JSON keys, counts, or diagnostics, so LLDB output/schema wording changes require coordinated updates.
- Threaded tests depend on target thread support and scheduler timing.

## Test and Build Signals
- Primary signal is the LLDB API test itself passing under dotest.
- Command assertions cover thread select 0x1ffffffff, thread select -t 0x1ffffffff, thread select 1 2 3, thread select -t 1234 1, thread select 0xffffffff, thread select -t 0xffffffff.
