# Research: sources/llvm-project/lldb/test/API/commands/watchpoints/multi_watchpoint_slots/TestWatchpointMultipleSlots.py

## Purpose
This LLDB API test verifies ARM/AArch64 watchpoint slot behavior when multiple watchpoints are attempted within the same word boundary.

## Important APIs/Data Structures
The main class is `WatchpointSlotsTestCase`. It uses `TestBase`, `lldbutil.run_break_set_by_file_and_line`, `line_number`, `self.expect`, and `self.runCmd`. LLDB commands include `file`, `run`, `thread list`, `breakpoint delete 1`, `watchpoint set variable byteArray[0]`, `watchpoint set variable byteArray[1]`, `watchpoint set variable byteArray[3]`, `watchpoint list -v 1`, `watchpoint delete 1`, and `process continue`.

## Control Flow
Setup builds `main.c`, loads the executable, sets a breakpoint before each byte write, and runs to that breakpoint. The test creates a watchpoint on `byteArray[0]`, expects a same-word watchpoint creation failure on non-Darwin platforms for `byteArray[1]`, continues to validate the first hit, deletes it, then creates another watchpoint on `byteArray[3]` and validates the later hit.

## Dependencies
Depends on `lldb`, `lldbsuite.test.decorators`, `lldbsuite.test.lldbtest`, `lldbsuite.test.lldbutil`, and the adjacent `main.c`/`Makefile`.

## Integration Points
Integrated into LLDB dotest discovery as an architecture-specific watchpoint command test. The source comment `// About to write byteArray` and variable names in `main.c` are direct contracts.

## Risks
- The test is explicitly ARM/AArch64-specific via `skipIf`, so running it elsewhere is not meaningful.
- Darwin debugserver behavior differs by allowing another watchpoint where other platforms report failure.
- Hardware watchpoint slot granularity and target ABI behavior are central to the expected results.

## Test and Build Signals
- C fixture builds successfully.
- The test passes when LLDB reports expected watchpoint creation/failure diagnostics and correct stop reasons.
- Platform skip behavior is part of the expected signal.
