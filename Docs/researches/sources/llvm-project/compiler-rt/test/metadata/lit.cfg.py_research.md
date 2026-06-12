# Research: sources/llvm-project/compiler-rt/test/metadata/lit.cfg.py

## Purpose

`sources/llvm-project/compiler-rt/test/metadata/lit.cfg.py` is a lit configuration file for sanitizer metadata tests. It defines test roots, suffixes, substitutions, platform filters, and sanitizer-specific compiler/run settings used by the adjacent regression tests.

## Important APIs and Data Structures

lit configuration keys used: `config.name`, `config.test_source_root`, `config.suffixes`, `config.target_os`, `config.target_arch`, `config.unsupported`, `os.path.dirname`.

## Control Flow

Configuration starts by naming the test suite and source root, then builds compiler flag lists and substitution strings. Conditional branches gate unsupported platforms, architecture-specific flags, and local `%run` behavior before lit discovers files by suffix.

## Dependencies

Dependencies are limited to the compiler-rt lit environment and standard language/runtime support visible from the source.

## Integration Points

Integrated by LLVM lit as configuration consumed by all tests in this directory or subtree. Connects to sanitizer coverage metadata callbacks and instrumentation emitted by the compiler.

## Risks

Changing substitutions or unsupported filters can silently affect many tests in the subtree, not just this file.

## Test and Build Signals

Build/test signal is successful inclusion or compilation in the surrounding compiler-rt lit/CMake suite; no standalone `RUN` line is visible in this file.
