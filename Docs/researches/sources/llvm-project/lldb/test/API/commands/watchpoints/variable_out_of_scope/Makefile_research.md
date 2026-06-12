# Research: sources/llvm-project/lldb/test/API/commands/watchpoints/variable_out_of_scope/Makefile

## Purpose
This makefile selects the C fixture for the variable-out-of-scope watchpoint scenario.

## Important APIs/Data Structures
The key build variable is `C_SOURCES := main.c`; shared LLDB test rules are included through `Makefile.rules`.

## Control Flow
The harness compiles `main.c` and the Python test attempts to set and validate a watchpoint on a local struct member.

## Dependencies
Depends on the adjacent C file and shared LLDB make rules.

## Integration Points
Used by `TestWatchedVarHitWhenInScope.py`, although the test itself is currently skipped.

## Risks
- This scenario is tied to a skipped test and known scope-tracking concerns, so the makefile may not be exercised regularly.
- Changing source selection would invalidate the intended local-variable scope case.

## Test and Build Signals
- C build would succeed when the skipped test is enabled.
- Runtime validation is controlled by the Python test's skip and watchpoint assertions.
