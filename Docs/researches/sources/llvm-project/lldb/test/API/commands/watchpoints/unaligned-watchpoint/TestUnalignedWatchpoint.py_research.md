# Research: sources/llvm-project/lldb/test/API/commands/watchpoints/unaligned-watchpoint/TestUnalignedWatchpoint.py

## Purpose
This LLDB API test verifies that an unaligned byte watchpoint is correctly associated with larger aligned writes that trigger hardware watchpoint traps.

## Important APIs/Data Structures
The main class is `UnalignedWatchpointTestCase`. It uses `lldb.SBFileSpec`, `lldbutil.run_to_source_breakpoint`, `watchpoint set variable a.buf[2]`, `process continue`, `thread list`, and `watchpoint list -v`.

## Control Flow
The test builds and runs to `break here`, sets a watchpoint on `a.buf[2]`, continues to the full-width assignment of `a.val`, expects a watchpoint stop and hit count 1, continues into the loop, and expects a second watchpoint stop and hit count 2.

## Dependencies
Depends on `lldb`, LLDB decorators, `TestBase`, `lldbutil`, and the adjacent C union fixture.

## Integration Points
Integrated into LLDB watchpoint command tests and tied to the union fields in `main.c`.

## Risks
- Hardware may report the trap address at the aligned doubleword rather than the byte address; this is the behavior under test.
- Changing stores in `main.c` can alter hit counts.
- Architecture-specific watchpoint address reporting can affect portability.

## Test and Build Signals
- C build succeeds.
- LLDB reports two watchpoint stops and `hit_count = 2` after the second continue.
