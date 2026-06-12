# Research: sources/llvm-project/lldb/test/API/commands/watchpoints/multiple_threads/TestWatchpointMultipleThreads.py

## Purpose
This LLDB API test verifies that write watchpoints on `g_val` work when set before thread start, after thread launch, after thread start, and after deletion.

## Important APIs/Data Structures
The main class is `WatchpointForMultipleThreadsTestCase` with helper `do_watchpoint_test`. It uses `lldb.SBFileSpec`, `lldbutil.run_to_source_breakpoint`, `self.expect`, `self.runCmd`, `process continue`, `thread list`, `thread backtrace all`, `watchpoint set variable -w write g_val`, `watchpoint list -v`, and `watchpoint delete 1`.

## Control Flow
Each scenario builds the fixture, runs to a selected source marker, sets a write watchpoint on `g_val`, continues, and verifies a watchpoint stop and hit count. The delete scenario loops until exit, deletes the watchpoint after the first hit, and asserts no further watchpoint events are observed.

## Dependencies
Depends on `re`, `lldb`, LLDB test decorators, `TestBase`, `lldbutil`, and the adjacent threaded C++ fixture.

## Integration Points
Integrated into LLDB dotest with `skipIfTargetDoesNotSupportThreads`. It relies on exact marker strings printed in `main.cpp`: `Before running the thread`, `After launching the thread`, and `After running the thread`.

## Risks
- Thread scheduling affects when the watched write occurs.
- Windows is marked flaky for two scenarios.
- Hit-count expectations depend on one designed watchpoint stop before optional deletion.

## Test and Build Signals
- Thread-enabled C++ build succeeds.
- LLDB reports watchpoint creation with size 4 and type write.
- `watchpoint list -v` reports hit counts 0 then 1, or no watchpoints after deletion.
