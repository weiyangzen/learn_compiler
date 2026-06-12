# Research: sources/llvm-project/compiler-rt/test/msan/Linux/lit.local.cfg.py

## Purpose

`sources/llvm-project/compiler-rt/test/msan/Linux/lit.local.cfg.py` is a lit configuration file for MemorySanitizer tests. It defines test roots, suffixes, substitutions, platform filters, and sanitizer-specific compiler/run settings used by the adjacent regression tests.

## Important APIs and Data Structures

Functions/entry points: `getRoot`.

lit configuration keys used: `config.parent`, `config.unsupported`.

## Control Flow

Configuration starts by naming the test suite and source root, then builds compiler flag lists and substitution strings. Conditional branches gate unsupported platforms, architecture-specific flags, and local `%run` behavior before lit discovers files by suffix.

## Dependencies

The path and APIs make this test Linux-specific; it depends on Linux libc/kernel behavior for the targeted syscall or library interface.

## Integration Points

Integrated by LLVM lit as configuration consumed by all tests in this directory or subtree. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

Changing substitutions or unsupported filters can silently affect many tests in the subtree, not just this file.

## Test and Build Signals

Build/test signal is successful inclusion or compilation in the surrounding compiler-rt lit/CMake suite; no standalone `RUN` line is visible in this file.
