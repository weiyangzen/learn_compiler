# Research: sources/llvm-project/compiler-rt/test/ubsan/TestCases/TypeCheck/Function/lit.local.cfg.py
## Purpose
Provides local lit configuration for the adjacent test directory, usually adding feature requirements, exclusions, or platform-specific constraints.

## Important APIs and Data Structures
- Configuration data touched: `target_os`, `unsupported`, `target_arch`, `android`.

## Control Flow
- When lit loads this file, it mutates `config` and `config.available_features` before tests in the directory are discovered.

## Dependencies
- Lit config fields touched: `target_os`, `unsupported`, `target_arch`, `android`.

## Integration Points
- Integrates with the main UBSan lit suite through `%clang`/`%clangxx` substitutions from `lit.common.cfg.py` and runtime behavior controlled by `UBSAN_OPTIONS`.
- This is harness infrastructure: downstream tests depend on its substitutions, features, dependencies, or suite registration rather than calling it directly.

## Risks
- Small configuration changes can have suite-wide impact because substitutions and feature names are consumed by many tests.

## Test and Build Signals
- No direct `RUN:` line is present; build/test signal comes from inclusion by adjacent tests or from lit/CMake loading this configuration.
