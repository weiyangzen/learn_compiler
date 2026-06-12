# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/feature_tests/commands/perfect/limit_steps/lit.local.cfg

## Purpose
Dexter feature test expected to model a passing or perfect command/debugger scenario.

## Important APIs/Data Structures
- configuration keys touched: config.unsupported.

## Control Flow
- DexLimitSteps narrows the stepping region before value or line expectations are evaluated.

## Dependencies
- no explicit source-level dependencies beyond the test harness

## Integration Points
- Integrated through Dexter feature-test discovery and LLVM lit execution.
- Adjacent tests inherit this configuration through lit's per-directory config loading.

## Risks
- Stepping behavior can shift with debug-info quality, inlining, and line-table changes.

## Test/Build Signals
- No explicit RUN line in this file; it is validated through parent lit configuration or a companion harness.
