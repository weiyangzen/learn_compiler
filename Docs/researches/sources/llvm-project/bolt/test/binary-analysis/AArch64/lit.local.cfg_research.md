# Research: sources/llvm-project/bolt/test/binary-analysis/AArch64/lit.local.cfg

## Purpose
This local lit configuration gates the AArch64 binary-analysis ptrauth/trap tests to environments where the target and platform requirements are satisfied.

## Important APIs and Data Structures
The important API is lit's `config` object, especially `config.available_features` and `config.unsupported` manipulation. The file is intentionally small and contains no test functions or data structures.

## Control Flow
When lit enters this directory, the local config is evaluated before tests are selected. It marks the directory unsupported when required AArch64 support is unavailable, preventing misleading failures from tests that cannot assemble or run.

## Dependencies
It depends on the parent BOLT `lit.cfg.py` having populated available target features and host features.

## Integration Points
This file integrates the AArch64 subdirectory into the broader BOLT lit suite by narrowing execution to valid configurations.

## Risks
Incorrect gating can either skip valid coverage or run target-specific tests on incompatible builders. Because the file is directory-wide, a mistake affects every AArch64 binary-analysis test below it.

## Test/Build Signals
Signals are lit feature selection results: tests in this directory should be listed or skipped consistently based on AArch64 target availability.
