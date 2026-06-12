# Research: sources/llvm-project/lldb/test/API/commands/expression/formatters/formatters.py

## Purpose
LLDB API test module for the `formatters` expression scenario. It defines module-level inline test registration and exercises inline `%self` commands embedded in companion source or helper methods invoked by the harness.

## Important APIs/Data Structures
- `lldb.SBTypeSummaryOptions`

## Control Flow
The module delegates execution to LLDB inline-test machinery; commands live in source comments.

## Dependencies
- `import lldb`

## Integration Points
This report only uses listed sources. Within the listed subset, the closest integration files are `Makefile`, `TestFormatters.py`, `foosynth.py`, `main.cpp`. The module depends on the LLDB test harness to map `self.build()`, `createTestTarget()`, `expect*`, and `lldbutil` calls onto the local fixture executable.

## Risks
- The main risk is false confidence from matching only one compiler/debug-info/runtime shape when expression evaluation behavior varies by target.

## Test and Build Signals
Test signal is provided by successful import and execution under the LLDB API test runner.

## Source Notes
- Lines: 41; bytes: 1273.
