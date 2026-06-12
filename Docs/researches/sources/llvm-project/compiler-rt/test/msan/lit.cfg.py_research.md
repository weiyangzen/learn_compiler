# Research: sources/llvm-project/compiler-rt/test/msan/lit.cfg.py

## Purpose

`sources/llvm-project/compiler-rt/test/msan/lit.cfg.py` is a lit configuration file for MemorySanitizer tests. It defines test roots, suffixes, substitutions, platform filters, and sanitizer-specific compiler/run settings used by the adjacent regression tests.

## Important APIs and Data Structures

Functions/entry points: `build_invocation`.

External C/C++/POSIX APIs under test: `backtrace`.

lit configuration keys used: `config.name`, `config.test_source_root`, `config.target_cflags`, `config.debug_info_flags`, `config.target_os`, `config.target_arch`, `config.cxx_mode_flags`, `config.clang`, `config.substitutions`, `config.suffixes`, `config.unsupported`, `config.host_arch`, `config.netbsd_noaslr_prefix`, `os.path.dirname`.

## Control Flow

Configuration starts by naming the test suite and source root, then builds compiler flag lists and substitution strings. Conditional branches gate unsupported platforms, architecture-specific flags, and local `%run` behavior before lit discovers files by suffix.

## Dependencies

literal test flags/substitutions: `-fsanitize=memory`, `-fsanitize=kernel-memory`, `%clang`, `%clangxx`, `%run`.

## Integration Points

Integrated by LLVM lit as configuration consumed by all tests in this directory or subtree. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

OS interactions can be sensitive to kernel/libc behavior, resource limits, ASLR, signal timing, or descriptor cleanup. Changing substitutions or unsupported filters can silently affect many tests in the subtree, not just this file.

## Test and Build Signals

Relevant compiler/runtime knobs visible in the file include `-fsanitize=memory`, `-fsanitize=kernel-memory`, `%clang`, `%clangxx`, `%run`.
