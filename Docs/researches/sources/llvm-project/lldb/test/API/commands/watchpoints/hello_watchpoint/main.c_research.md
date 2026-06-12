# Research: sources/llvm-project/lldb/test/API/commands/watchpoints/hello_watchpoint/main.c

## Purpose
This C fixture supports the basic LLDB watchpoint test by exposing a global integer, adjacent globals, and a predictable write to `global` after a source-marked breakpoint.

## Important APIs/Data Structures
The important data are `int32_t global`, `gchar1`, `gchar2`, and the `main` function. The declaration comment on `global` and the breakpoint comment before the write are contracts used by the Python test.

## Control Flow
`main` prints the address of `global`, stops at the marked line in the debugger, writes `global = 20`, mutates neighboring globals, updates a local, and prints final values. The single write to `global` is intended to produce one write-watchpoint hit while later reads should not stop a write-only watchpoint.

## Dependencies
Depends on the C standard headers `stdio.h` and `stdint.h`.

## Integration Points
Built by the adjacent `Makefile` and driven by `TestMyFirstWatchpoint.py`, which sets a breakpoint at the comment, installs `watchpoint set variable -w write global`, and checks the declaration line and hit count.

## Risks
- Moving comments or the `global` declaration changes line-number expectations.
- Adding extra writes to `global` would change the expected watchpoint hit count.
- Neighboring globals help expose false positives, so layout-sensitive changes can weaken the test.

## Test and Build Signals
- C compilation succeeds through the LLDB API test harness.
- LLDB stops at the marked breakpoint and later reports one watchpoint hit for `global`.
