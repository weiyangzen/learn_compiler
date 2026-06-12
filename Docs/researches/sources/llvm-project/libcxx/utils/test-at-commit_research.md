# Research: sources/llvm-project/libcxx/utils/test-at-commit

## Purpose
Runs a libc++ test suite from a chosen commit against an installed libc++ tree, enabling historical compatibility and performance investigations.

## Important APIs/Data Structures
Key constants are `LIT_CONFIG_FILE`, a generated lit config template, and `LIBCXX_REQUIRED_DIRECTORIES`, a best-effort monorepo subset needed to configure runtimes. Helpers are `checkout_subdirectories`, `exists_in_commit`, and `directory_path`.

## Control Flow
The CLI resolves build/install paths and optional lit arguments. If a test-suite commit is specified, it archives only existing required directories from Git into a temporary checkout. It writes a temporary lit config, configures `runtimes` with CMake/Ninja and libc++/libc++abi enabled, then invokes `libcxx-lit`.

## Dependencies
Uses Python `argparse`, `os`, `pathlib`, `subprocess`, `sys`, and `tempfile`. Runtime requires Git, tar, CMake, Ninja, and sibling `libcxx-lit`.

## Integration Points
The generated config imports `libcxx.test.params` and `libcxx.test.config`, so it reuses the normal test parameter pipeline.

## Risks
`ArgumentError` is referenced without qualification/import. Historical directory requirements are explicitly approximate. Older commits may not configure with current CMake assumptions.

## Test/Build Signals
Signals are CMake configure output and lit results in the selected build directory. Non-zero subprocess status fails the run.
