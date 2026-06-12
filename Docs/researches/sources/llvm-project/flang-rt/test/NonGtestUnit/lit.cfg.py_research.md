# Research: sources/llvm-project/flang-rt/test/NonGtestUnit/lit.cfg.py

## Purpose
Defines the lit configuration for legacy or non-GoogleTest flang-rt unit-test executables.

## Important APIs/data structures
Sets `config.name` to `flang-rt-OldUnit`, declares executable suffixes `[".test", ".test.exe"]`, assigns `config.test_source_root` to the built `unittests` directory, assigns `config.test_exec_root`, and selects `lit.formats.ExecutableTest()`.

## Control flow
When lit loads this configuration, it searches the built unit-test directory for files with the configured suffixes and runs them as standalone executables. The file does not define substitutions or feature flags; those are supplied by the generated site config and parent LLVM lit environment.

## Dependencies
Depends on Python `os`, `lit.formats`, and site-config variables `flangrt_binary_dir` and `flang_rt_binary_test_dir`.

## Integration points
Used with non-gtest tests produced by `add_flangrt_nongtest_unittest`, such as evaluate tests that use `flang/Testing/testing.h` instead of GoogleTest.

## Risks
Discovery depends on built executable suffixes matching CMake output. Cross-compilation or missing non-gtest binaries will make the suite empty or unrunnable.

## Test/build signals
Lit should list executable `.test` or `.test.exe` files under the binary `unittests` tree and execute them directly.
