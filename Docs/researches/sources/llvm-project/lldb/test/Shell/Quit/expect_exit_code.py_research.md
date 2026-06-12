# Research: sources/llvm-project/lldb/test/Shell/Quit/expect_exit_code.py

## Purpose
This Python helper verifies process exit-code behavior for LLDB quit-related shell tests.

## Important APIs/Data Structures
- Functions or entry points detected: `print, exit`.

## Control Flow
- Control flow starts at the Python module entry point or imported helper functions, parses command-line arguments if present, and exits with an integer status.
- The fixture uses threads or synchronization, so scheduler timing and stop-thread selection are part of the observed behavior.

## Dependencies
- Python 3 runtime

## Integration Points
- Integrated as an input fixture for a sibling LLDB shell test, not as production LLDB code.

## Risks
- Script behavior depends on available modules and exact file layout assumptions from the invoking lit test.

## Test and Build Signals
- Primary signal is the sibling lit test that compiles, imports, or references this fixture; this input file generally has no embedded `RUN` lines.
- Script signal: execute through the invoking test and confirm exit status/output and any in-place file rewrite behavior.
