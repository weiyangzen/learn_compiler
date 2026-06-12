# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/lit.cfg.py

## Purpose
This lit configuration registers clangd unit tests as GoogleTest-based tests and prepares the runtime environment for executing the clangd unit-test binary from the build tree.

## Important APIs/data structures
It sets `config.name`, `config.test_format = lit.formats.GoogleTest('.', 'Tests')`, `config.test_source_root`, `config.test_exec_root`, `lit_config.parallelism_groups['clangd']`, `config.parallelism_group`, dynamic-library path environment variables, and `CLANG_NO_DEFAULT_CONFIG`.

## Control flow
The script imports lit helpers, computes a usable core count, limits clangd tests to roughly one quarter of cores because each test may use several threads, selects the platform-specific shared-library path variable, prepends build library directories to it, and disables user/system clang config loading.

## Dependencies
It depends on `lit.formats`, `lit.util`, `platform`, `os`, `sys`, and build-provided config attributes such as `clangd_binary_dir`, `shlibdir`, and `llvm_libs_dir`.

## Integration points
Lit uses this file when running `clangd` unit tests. The GoogleTest format discovers tests under the `Tests` executable namespace, and the parallelism group affects scheduler behavior across the LLVM test suite.

## Risks
Incorrect dynamic-library paths can make tests fail at process startup. Removing the parallelism cap can overcommit machines because many clangd unit tests are internally threaded. Dropping `CLANG_NO_DEFAULT_CONFIG` can make local user configuration leak into deterministic test runs.

## Test/build signals
The signal is successful lit discovery and execution of clangd unit tests. Environment failures typically appear as missing shared libraries, unexpected config-dependent behavior, or excessive parallel test load.
