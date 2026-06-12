# Research: sources/llvm-project/lldb/test/API/commands/watchpoints/watch_tagged_addr/TestWatchTaggedAddress.py

## Purpose
This LLDB API test verifies that watchpoints can be installed and hit when memory is accessed through tagged or pointer-authenticated AArch64 addresses.

## Important APIs/Data Structures
The main class is `TestWatchTaggedAddresses` with `setUp`, `test_watch_hit_tagged_ptr_access`, `test_watch_set_on_tagged_ptr`, and `verify_watch_hits`. It uses `isAArch64PAuth`, `run_break_set_by_symbol`, `run_break_set_by_file_and_line`, `watchpoint set variable global_var`, `watchpoint set expression -s 4 -- tagged_ptr`, `thread backtrace`, `watchpoint list -v`, `watchpoint delete 1`, and `process status`.

## Control Flow
Setup skips unsupported targets, builds, and loads the executable. One test sets a watchpoint on untagged `global_var` before tagged-pointer access; the other stops after `tagged_ptr` exists and sets an expression watchpoint on that tagged pointer. Both paths call `verify_watch_hits`, which expects two watchpoint stops, hit count 2, deletion of the watchpoint, continuation, and process exit.

## Dependencies
Depends on `lldb`, LLDB decorators, `TestBase`, `lldbutil`, the adjacent C fixture, Linux AArch64, and pointer authentication support.

## Integration Points
Integrated as a watchpoint command test gated by architecture and OS decorators. It relies on `main.c` defining `global_var`, `tagged_ptr`, and source comments for declaration and breakpoint locations.

## Risks
- Only meaningful on AArch64 Linux targets supporting pointer authentication.
- Hardware or runtime destructor writes near globals can trigger extra hits, so the test deletes the watchpoint before process exit.
- Tagged-address normalization and watchpoint address matching are architecture-sensitive.

## Test and Build Signals
- Build succeeds with the AArch64 PAC flag.
- LLDB reports two watchpoint stops and `hit_count = 2` for both watchpoint setup modes.
- Unsupported environments should skip cleanly.
