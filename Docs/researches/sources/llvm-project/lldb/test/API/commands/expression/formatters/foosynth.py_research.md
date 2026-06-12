# Research: sources/llvm-project/lldb/test/API/commands/expression/formatters/foosynth.py

## Purpose
LLDB API test module for the `formatters` expression scenario. It defines module-level inline test registration and exercises inline `%self` commands embedded in companion source or helper methods invoked by the harness.

## Important APIs/Data Structures
- `method __init__()`
- `method update()`
- `method num_children()`
- `method get_child_at_index()`
- `method get_child_index()`
- `method adjust_for_architecture()`
- `lldb.eByteOrderLittle`

## Control Flow
The module delegates execution to LLDB inline-test machinery; commands live in source comments.

## Dependencies
- `import lldb`

## Integration Points
This report only uses listed sources. Within the listed subset, the closest integration files are `Makefile`, `TestFormatters.py`, `formatters.py`, `main.cpp`. The module depends on the LLDB test harness to map `self.build()`, `createTestTarget()`, `expect*`, and `lldbutil` calls onto the local fixture executable.

## Risks
- The main risk is false confidence from matching only one compiler/debug-info/runtime shape when expression evaluation behavior varies by target.

## Test and Build Signals
Test signal is provided by successful import and execution under the LLDB API test runner.

## Source Notes
- Lines: 33; bytes: 932.
