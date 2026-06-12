# Research: sources/llvm-project/compiler-rt/test/nsan/lit.cfg.py

## Purpose

`sources/llvm-project/compiler-rt/test/nsan/lit.cfg.py` is a lit configuration file for NumericalStabilitySanitizer tests. It defines test roots, suffixes, substitutions, platform filters, and sanitizer-specific compiler/run settings used by the adjacent regression tests.

## Important APIs and Data Structures

Functions/entry points: `build_invocation`.

lit configuration keys used: `config.name`, `config.name_suffix`, `config.test_source_root`, `config.suffixes`, `config.target_cflags`, `config.cxx_mode_flags`, `config.clang`, `config.substitutions`, `config.target_os`, `config.unsupported`, `os.path.dirname`.

## Control Flow

Configuration starts by naming the test suite and source root, then builds compiler flag lists and substitution strings. Conditional branches gate unsupported platforms, architecture-specific flags, and local `%run` behavior before lit discovers files by suffix.

## Dependencies

literal test flags/substitutions: `-fsanitize=numerical`, `%clang`, `%clangxx`.

## Integration Points

Integrated by LLVM lit as configuration consumed by all tests in this directory or subtree. Connects to NumericalStabilitySanitizer instrumentation and runtime reporting of floating-point instability.

## Risks

Changing substitutions or unsupported filters can silently affect many tests in the subtree, not just this file.

## Test and Build Signals

Relevant compiler/runtime knobs visible in the file include `-fsanitize=numerical`, `%clang`, `%clangxx`.
