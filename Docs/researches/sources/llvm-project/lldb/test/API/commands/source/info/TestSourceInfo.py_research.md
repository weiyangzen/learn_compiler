# Research: sources/llvm-project/lldb/test/API/commands/source/info/TestSourceInfo.py

## Purpose
Registers an inline LLDB API test that reads `%self.expect` directives embedded in the adjacent C++ files for the `source info` command.

## Important APIs/Data Structures
Python test/module symbols: no explicit class or function definitions beyond module-level harness setup.

## Control Flow
The LLDB test harness builds or loads the fixture, drives debugger commands through `self.expect`, `self.runCmd`, direct SB API calls, or trace helper methods, then checks output substrings, errors, JSON metrics, stop reasons, or API state.

## Dependencies
lldbsuite.test.

## Integration Points
Integrated by LLDB dotest discovery as part of LLDB source info command tests; it depends on adjacent fixtures and shared `lldbsuite`/trace-test helpers rather than standalone execution.

## Risks
- Tests assert exact command substrings, JSON keys, counts, or diagnostics, so LLDB output/schema wording changes require coordinated updates.

## Test and Build Signals
- Primary signal is the LLDB API test itself passing under dotest.
