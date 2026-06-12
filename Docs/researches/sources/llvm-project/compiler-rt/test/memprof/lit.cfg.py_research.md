# Research: sources/llvm-project/compiler-rt/test/memprof/lit.cfg.py

## Purpose

`sources/llvm-project/compiler-rt/test/memprof/lit.cfg.py` is a lit configuration file for MemProfiler tests. It defines test roots, suffixes, substitutions, platform filters, and sanitizer-specific compiler/run settings used by the adjacent regression tests.

## Important APIs and Data Structures

Functions/entry points: `get_required_attr`.

lit configuration keys used: `config.fatal`, `config.name`, `config.name_suffix`, `config.default_sanitizer_opts`, `config.environment`, `config.substitutions`, `config.test_source_root`, `config.cxx_mode_flags`, `config.debug_info_flags`, `config.memprof_dynamic`, `config.available_features`, `config.clang`, `config.compiler_rt_libdir`, `config.target_suffix`, `config.bits`, `config.suffixes`, `config.target_os`, `config.unsupported`, `and 4 more`.

## Control Flow

Configuration starts by naming the test suite and source root, then builds compiler flag lists and substitution strings. Conditional branches gate unsupported platforms, architecture-specific flags, and local `%run` behavior before lit discovers files by suffix.

## Dependencies

literal test flags/substitutions: `MEMPROF_OPTIONS`, `%clang`, `%clangxx`.

## Integration Points

Integrated by LLVM lit as configuration consumed by all tests in this directory or subtree. Connects to MemProfiler allocation profiling, profile dumping, and stack/context reporting checks.

## Risks

Changing substitutions or unsupported filters can silently affect many tests in the subtree, not just this file.

## Test and Build Signals

Relevant compiler/runtime knobs visible in the file include `MEMPROF_OPTIONS`, `%clang`, `%clangxx`.
