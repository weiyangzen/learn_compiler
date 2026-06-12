# Research: sources/llvm-project/lldb/test/API/commands/watchpoints/variable_out_of_scope/main.c

## Purpose
This C fixture provides a local struct member for testing whether LLDB variable watchpoints stop only while the variable is in scope.

## Important APIs/Data Structures
The main type is `mystruct` with members `int a` and `float b`. `main` declares local `mystruct c` and writes both members.

## Control Flow
`main` creates `c`, writes `c.a = 5`, writes `c.b = 3.6`, and returns. The Python test intends to watch `c.a` and verify only the write to that member triggers.

## Dependencies
No external headers are required.

## Integration Points
Built by the local makefile and referenced by `TestWatchedVarHitWhenInScope.py` through the local variable expression `c.a`.

## Risks
- Local variable debug info and scope tracking are central to the test and may vary by compiler settings.
- The source currently backs a skipped test, so it may receive less regular validation.
- Formatting lacks a trailing newline after the closing brace, which is harmless for C but can show up in tooling diffs.

## Test and Build Signals
- C compilation succeeds.
- If the skipped test is enabled, LLDB should report one watchpoint hit for `c.a`.
