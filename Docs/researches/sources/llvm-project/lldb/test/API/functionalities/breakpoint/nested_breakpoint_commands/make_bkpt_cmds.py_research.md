# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/nested_breakpoint_commands/make_bkpt_cmds.py

## Purpose
- This Python helper module supports LLDB breakpoint functionality coverage for nested breakpoint commands by providing scripted breakpoint resolver or callback logic loaded by a neighboring test.
- Its callback contract centers on `set_globals`, `outer_callback`, `nested_bp_callback`.

## Important APIs/Data Structures
- Imports: `import lldb`.
- Helper/callback methods: `set_globals`, `outer_callback`, `nested_bp_callback`.
- Scripted breakpoint hook methods visible in this file: `nested_bp_callback`, `outer_callback`, `set_globals`.
- LLDB/SB API surface includes `lldb.SBFrame`.

## Control Flow
- Outer breakpoint commands install nested breakpoint callbacks, then nested callbacks mutate globals to prove callback execution order.

## Dependencies
- Depends on the LLDB Python API and local test-runner import path.

## Integration Points
- Located beside the Makefile/source fixtures that the LLDB API test runner builds or loads.

## Risks
- Process/thread scheduling and stop ordering can be timing-sensitive.
- Scripted breakpoint callbacks depend on exact LLDB Python callback signatures and `SBStructuredData` argument shapes.

## Test and Build Signals
- Run signal: execute the corresponding LLDB API test so this file is imported or run under the test harness.
- Pass/fail signal is indirect: neighboring tests must successfully import this module and observe expected scripted breakpoint binding/hit behavior.
