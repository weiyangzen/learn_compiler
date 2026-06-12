# Research: sources/llvm-project/libcxx/test/libcxx/gdb/gdb_pretty_printer_test.py

## Purpose
Implements the Python-side GDB command driver used by libc++ pretty-printer tests to run an inferior program, stop at test checkpoints, print values, and compare them with expectations.

## Important APIs/Data Structures
Important APIs/data structures include `gdb.Command`, `gdb.Breakpoint`, `gdb.events.exited`, optional `gdb.execute_mi`, JSON formatting of child values, regex matching through `re`, and globals `test_failures`, `has_run_tests`, and `has_execute_mi`.

## Control Flow
At import time the script disables paging, enables pretty printing when MI support exists, registers `print_and_compare`, installs a silent breakpoint on `StopForDebugger`, connects an exit handler, and runs the inferior. Each breakpoint invocation walks stack frames to find the compare helper and test location, obtains either a pretty-printed value or list children, compares it to the expected string or regex, and records pass/fail output.

## Dependencies
Depends on the embedded GDB Python API, MI support for list-child tests, and the companion C++ pretty-printer test framework that provides `StopForDebugger`, compare helper stack frames, and `expectation` variables.

## Integration Points
This is the automation layer for libc++ GDB pretty-printer tests. It converts C++ test cases into GDB commands and process exit status so lit can report failures precisely by source location.

## Risks
Risks include GDB version differences, missing `execute_mi`, ptrace/run permission failures, frame-name changes in the C++ helper code, and pretty-printer output formatting differences. The script deliberately fails if the inferior exits without running any tests.

## Test/Build Signals
No explicit lit directive was extracted from the file; integration depends on inclusion by nearby tests or harness code.
