# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/feature_tests/lit.local.cfg

## Purpose
This .cfg file is part of the listed debug-info test subset and has 8 lines.

## Important APIs/Data Structures
- configuration keys touched: config.unsupported, config.name, config.suffixes, config.test_retry_attempts.

## Control Flow
- The file is interpreted by the surrounding test harness rather than executing a large local algorithm.

## Dependencies
- no explicit source-level dependencies beyond the test harness

## Integration Points
- Integrated through Dexter feature-test discovery and LLVM lit execution.
- Adjacent tests inherit this configuration through lit's per-directory config loading.

## Risks
- Primary risk is fixture brittleness: small source-line or directive changes can alter the expected debug trace.

## Test/Build Signals
- No explicit RUN line in this file; it is validated through parent lit configuration or a companion harness.
