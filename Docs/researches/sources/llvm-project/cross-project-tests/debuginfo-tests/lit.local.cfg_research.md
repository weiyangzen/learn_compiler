# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/lit.local.cfg

## Purpose
lit configuration file that scopes how the adjacent debug-info tests are discovered or run.

## Important APIs/Data Structures
- configuration keys touched: config.unsupported.

## Control Flow
- The file is interpreted by the surrounding test harness rather than executing a large local algorithm.

## Dependencies
- no explicit source-level dependencies beyond the test harness

## Integration Points
- Adjacent tests inherit this configuration through lit's per-directory config loading.

## Risks
- Primary risk is fixture brittleness: small source-line or directive changes can alter the expected debug trace.

## Test/Build Signals
- No explicit RUN line in this file; it is validated through parent lit configuration or a companion harness.
