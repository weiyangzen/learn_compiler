# Research: sources/llvm-project/lldb/test/API/test_runner/test/inferior.py

## Purpose
- Carries the LLDB API test described by its module docstring: "Inferior program used by process control tests."

## Important APIs/Data Structures
- `parse_args` is a module-level helper or test utility.
- `handle_ignore_signals` is a module-level helper or test utility.
- `handle_sleep` is a module-level helper or test utility.
- `handle_launch_children` is a module-level helper or test utility.
- `handle_never_return` is a module-level helper or test utility.
- `main` is a module-level helper or test utility.

## Control Flow
- The module exposes helpers that are called by adjacent tests; control enters through those helper functions rather than through standalone execution.

## Dependencies
- Imports: `argparse`, `datetime`, `signal`, `subprocess`, `sys`, `time`.
- Normally built by the LLDB test suite from fixtures in `sources/llvm-project/lldb/test/API/test_runner/test` and shared `Makefile.rules` infrastructure where present.

## Integration Points
- Integrates with adjacent LLDB test-suite fixtures and the test runner discovery conventions.

## Risks
- Timing, process scheduling, pseudo-terminal, or timeout behavior can make this test sensitive under slow or remote builders.

## Test and Build Signals
- Assertions look for scenario-specific strings or state such as `Inferior program used by process control tests.`, `--launch-child-share-handles`, `launch a child inferior.py that shares stdout/stderr/stdio and never returns`.
