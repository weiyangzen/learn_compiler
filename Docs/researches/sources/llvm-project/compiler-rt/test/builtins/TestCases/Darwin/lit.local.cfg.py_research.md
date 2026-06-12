# Research: sources/llvm-project/compiler-rt/test/builtins/TestCases/Darwin/lit.local.cfg.py

## Purpose
Applies Darwin-specific lit gating for builtins tests so the local directory only participates when the parent builtins configuration has Darwin platform information.

## Important APIs/Data Structures
- Python/lit configuration names touched include `def getRoot`, `config.parent`, `config.unsupported`.

## Control Flow
The configuration executes at lit discovery time: it derives the relevant root or target properties, mutates `config` feature and substitution state, and may mark the directory unsupported before tests are enumerated.

## Dependencies
- Builtins tests depend on `%clang_builtins`, `%librt`, `%run`, compiler-rt builtin headers such as `int_lib.h`/`fp_test.h` when included, and target features emitted by the builtins CMake/lit configuration.

## Integration Points
- The file is loaded by lit before test execution and is an integration point for substitutions, available features, target triples, and unsupported-platform filtering.

## Risks
- Target-specific ABI/platform assumptions mean host-only edits may pass locally while failing on the intended architecture or OS.

## Test/Build Signals
- Build/test signal is structural: successful CMake/lit configuration or successful process exit is the expected result.
