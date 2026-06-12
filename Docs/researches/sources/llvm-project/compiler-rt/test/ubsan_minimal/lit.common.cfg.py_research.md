# Research: sources/llvm-project/compiler-rt/test/ubsan_minimal/lit.common.cfg.py
## Purpose
Configures the UBSan minimal lit test environment, substitutions, suffixes, and target feature gating used by the minimal runtime tests.

## Important APIs and Data Structures
- Functions/callbacks: `get_required_attr`, `build_invocation`.

## Control Flow
- The file exposes helper/callback functions (`get_required_attr`, `build_invocation`) that are invoked directly by the test body or by the sanitizer runtime.
- When lit loads this file, it mutates `config` and `config.available_features` before tests in the directory are discovered.

## Dependencies
- Python imports: `os`.
- Lit config fields touched: `fatal`, `test_source_root`, `name`, `name_suffix`, `clang`, `cxx_mode_flags`, `substitutions`, `suffixes`, `target_os`, `unsupported`, `test_cfi`, `available_features`.

## Integration Points
- Integrates with the minimal UBSan runtime suite, where diagnostics are intentionally terse and often matched by handler/type names rather than full rich reports.
- This is harness infrastructure: downstream tests depend on its substitutions, features, dependencies, or suite registration rather than calling it directly.

## Risks
- Small configuration changes can have suite-wide impact because substitutions and feature names are consumed by many tests.

## Test and Build Signals
- No direct `RUN:` line is present; build/test signal comes from inclusion by adjacent tests or from lit/CMake loading this configuration.
