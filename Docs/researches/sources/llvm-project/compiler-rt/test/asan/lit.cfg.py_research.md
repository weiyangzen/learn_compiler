# Research: sources/llvm-project/compiler-rt/test/asan/lit.cfg.py

## Purpose
Defines the lit configuration for the AddressSanitizer test suite, including formats, substitutions, features, target filters, and environment setup used by ASan tests.

## Important APIs/Data Structures
- Python/lit configuration names touched include `def get_required_attr`, `config.fatal`, `config.name`, `config.name_suffix`, `config.default_sanitizer_opts`, `config.target_os`, `config.apple_platform`, `config.target_arch`, `config.environment`, `config.substitutions`, `config.test_source_root`, `config.compiler_id`.

## Control Flow
The configuration executes at lit discovery time: it derives the relevant root or target properties, mutates `config` feature and substitution state, and may mark the directory unsupported before tests are enumerated.

## Dependencies
- ASan lit substitutions such as `%clang_asan`, `%clangxx_asan`, `%env_asan_opts`, `%run`, and `FileCheck` drive compilation and report matching when present.

## Integration Points
- The file is loaded by lit before test execution and is an integration point for substitutions, available features, target triples, and unsupported-platform filtering.

## Risks
- Report text and line-sensitive `FileCheck` patterns can be brittle when instrumentation, symbolization, or optimizer behavior changes.

## Test/Build Signals
- Build/test signal is structural: successful CMake/lit configuration or successful process exit is the expected result.
