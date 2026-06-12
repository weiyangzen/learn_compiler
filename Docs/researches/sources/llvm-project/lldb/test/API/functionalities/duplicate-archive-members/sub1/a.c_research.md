# Research: sources/llvm-project/lldb/test/API/functionalities/duplicate-archive-members/sub1/a.c

## Purpose
This fixture source supplies executable or library code for archive-symbol coverage for two archive members with colliding object basenames but different functions and globals. Its visible symbols include `b`, `__b_global`.

## Important APIs/data structures
Important symbols/data structures include `b`, `__b_global`. External interfaces come from standard C/C++ runtime or sibling headers. The fixture intentionally keeps APIs small so debugger behavior is driven by symbol names, break comments, globals, and process actions.

## Control Flow
Runtime control is intentionally compact: execution reaches debugger break comments if present, then calls key operations `b`. The source is shaped so the Python test can stop at deterministic lines or observe process transitions.

## Dependencies
Dependencies are headers/libraries visible in the source: none. The file also depends on sibling listed sources through declarations, linker inputs, or test breakpoints in its directory.

## Integration Points
Integration point is the paired Python test in the same listed fixture directory. Breakpoint comments, function names, globals, exit codes, or signal behavior give the debugger observable anchors for archive-symbol coverage for two archive members with colliding object basenames but different functions and globals.

## Risks
Primary risks: the fixture is small, so most risk comes from changing names or observable values that tests assert.

## test/build signals
Build signal is successful compilation and linkage under the sibling Makefile. Test signal is LLDB resolving the file/function names, stopping at marked lines, and observing the expected variable, signal, exit, archive, loader, or fork behavior.
