# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/llgdb-tests/lit.local.cfg

## Purpose
LLDB/GDB debug-info regression test used by the LLVM cross-project debuginfo suite.

## Important APIs/Data Structures
- configuration keys touched: config.unsupported.

## Control Flow
- The file is interpreted by the surrounding test harness rather than executing a large local algorithm.

## Dependencies
- no explicit source-level dependencies beyond the test harness

## Integration Points
- Integrated through llgdb test scripts that compile the fixture and drive LLDB/GDB commands.
- Adjacent tests inherit this configuration through lit's per-directory config loading.

## Risks
- Debugger command syntax and pretty-printed output may differ across LLDB/GDB revisions.

## Test/Build Signals
- No explicit RUN line in this file; it is validated through parent lit configuration or a companion harness.
