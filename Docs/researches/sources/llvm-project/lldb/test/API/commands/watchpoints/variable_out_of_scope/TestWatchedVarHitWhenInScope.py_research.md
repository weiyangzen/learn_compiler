# Research: sources/llvm-project/lldb/test/API/commands/watchpoints/variable_out_of_scope/TestWatchedVarHitWhenInScope.py

## Purpose
This LLDB API test documents a desired behavior where a variable watchpoint on `c.a` should only hit while the variable is in scope, but the test is currently skipped.

## Important APIs/Data Structures
The main class is `WatchedVariableHitWhenInScopeTestCase`. It uses `TestBase`, `lldbutil.run_break_set_by_symbol`, `watchpoint set variable c.a`, `watchpoint list -v`, `process continue`, `thread list`, and `process status`.

## Control Flow
If enabled, the test would build the C fixture, stop at `main`, set a watchpoint on local member `c.a`, continue to the write, expect one watchpoint stop, continue to process exit, and verify a final hit count of 1.

## Dependencies
Depends on `lldb`, `lldbsuite.test.lldbtest`, `lldbsuite.test.lldbutil`, LLDB decorators, and the adjacent C fixture.

## Integration Points
Integrated as a watchpoint command test but marked `@skip`. It captures historical scope-tracking behavior and Android kernel skip notes for older ARM/AArch64 API levels.

## Risks
- The file comments state the old implementation of scope-sensitive watchpoint expression hits was incorrect and needs a clearer API.
- Because it is skipped, regressions in the intended behavior are not actively caught.
- Local-variable lifetime/debug-info differences can make this scenario fragile.

## Test and Build Signals
- Current expected signal is skip, not execution.
- If re-enabled, success would require one watchpoint hit while `c.a` is in scope and process exit without later hits.
