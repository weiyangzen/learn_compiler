# Research: sources/llvm-project/compiler-rt/test/asan_abi/lit.cfg.py

## Purpose
Defines lit configuration for ASan ABI compatibility tests, including compiler substitutions, target features, and runtime linkage settings.

## Important APIs/Data Structures
- Python/lit configuration names touched include `def get_required_attr`, `config.fatal`, `config.name`, `config.name_suffix`, `config.default_sanitizer_opts`, `config.environment`, `config.substitutions`, `config.test_source_root`, `config.cxx_mode_flags`, `config.debug_info_flags`, `config.available_features`, `def build_invocation`.

## Control Flow
The configuration executes at lit discovery time: it derives the relevant root or target properties, mutates `config` feature and substitution state, and may mark the directory unsupported before tests are enumerated.

## Dependencies
- ASan ABI tests depend on the ASan ABI lit suite and compiler/runtime substitutions configured for interface-link validation.

## Integration Points
- The file is loaded by lit before test execution and is an integration point for substitutions, available features, target triples, and unsupported-platform filtering.

## Risks
- The primary risk is changing the test stimulus without updating the lit expectations, which could reduce coverage or make the test flaky.

## Test/Build Signals
- Build/test signal is structural: successful CMake/lit configuration or successful process exit is the expected result.
