# Research: sources/llvm-project/compiler-rt/test/ubsan/lit.common.cfg.py
## Purpose
Configures the main UBSan lit test environment, sanitizer mode selection, compiler substitutions, default runtime options, suffixes, and platform support.

## Important APIs and Data Structures
- Functions/callbacks: `get_required_attr`, `build_invocation`.

## Control Flow
- The file exposes helper/callback functions (`get_required_attr`, `build_invocation`) that are invoked directly by the test body or by the sanitizer runtime.
- When lit loads this file, it mutates `config` and `config.available_features` before tests in the directory are discovered.

## Dependencies
- Python imports: `os`.
- Lit config fields touched: `fatal`, `name`, `name_suffix`, `test_source_root`, `default_sanitizer_opts`, `available_features`, `target_arch`, `environment`, `substitutions`, `clang`, `cxx_mode_flags`, `debug_info_flags`, `... 6 more omitted for brevity.`.

## Integration Points
- Integrates with the main UBSan lit suite through `%clang`/`%clangxx` substitutions from `lit.common.cfg.py` and runtime behavior controlled by `UBSAN_OPTIONS`.
- This is harness infrastructure: downstream tests depend on its substitutions, features, dependencies, or suite registration rather than calling it directly.

## Risks
- Small configuration changes can have suite-wide impact because substitutions and feature names are consumed by many tests.

## Test and Build Signals
- No direct `RUN:` line is present; build/test signal comes from inclusion by adjacent tests or from lit/CMake loading this configuration.
