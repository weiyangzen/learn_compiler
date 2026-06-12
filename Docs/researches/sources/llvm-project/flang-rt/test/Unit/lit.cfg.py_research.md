# Research: sources/llvm-project/flang-rt/test/Unit/lit.cfg.py

## Purpose
Defines lit discovery and execution for GoogleTest-based flang-rt unit-test binaries.

## Important APIs/data structures
Sets `config.name` to `flang-rt-Unit`, leaves `config.suffixes` empty because GoogleTest discovery does not rely on source suffixes, points `config.test_source_root` at the binary `unittests` tree, sets `config.test_exec_root`, and uses `lit.formats.GoogleTest(config.llvm_build_mode, "Tests")`.

## Control flow
Lit loads the generated site config first, then this file tells lit to discover GoogleTest tests in built binaries matching the GoogleTest format's conventions. The `"Tests"` suffix is part of the executable naming scheme expected by the LLVM lit GoogleTest adapter.

## Dependencies
Depends on Python `os`, `lit.formats`, and generated variables `flangrt_binary_dir`, `flang_rt_binary_test_dir`, and `llvm_build_mode`.

## Integration points
Consumes binaries produced by `add_flangrt_unittest`, primarily `RuntimeTests` and optional CUDA runtime tests.

## Risks
If CMake target names or GoogleTest executable naming conventions change, lit may stop discovering tests. Build-mode mismatches can also point lit at the wrong binary subdirectory.

## Test/build signals
Successful `check-flang-rt` should enumerate individual GoogleTest cases from flang-rt unit-test binaries rather than treating C++ source files as lit scripts.
