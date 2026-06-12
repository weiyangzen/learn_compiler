# Research: sources/llvm-project/compiler-rt/lib/tysan/lit.cfg

## Purpose
This lit configuration defines how TypeSanitizer tests are compiled and when they are supported.

## Important APIs/data structures
It sets `config.name`, `config.test_source_root`, `%clang_tysan`, `%clangxx_tysan`, `config.suffixes`, `config.unsupported`, and the `stable-runtime` feature.

## Control flow
The file builds compiler invocations with `-fsanitize=type`, frame-pointer-preserving flags, target flags, and debug-info flags. It registers C and C++ substitutions, enables `.c`, `.cc`, and `.cpp` suffixes, marks non-Linux targets unsupported, and marks non-aarch64 targets as having stable runtime.

## Dependencies
It depends on lit's `config`, `config.clang`, target flags, C++ mode flags, and debug info flags.

## Integration points
TySan test files use `%clang_tysan` and `%clangxx_tysan` substitutions. The runtime support declared in CMake must be available to these compiler invocations.

## Risks
Support gating is narrow: Linux only, with special aarch64 feature handling. Missing frame-pointer flags would degrade stack traces in diagnostics.

## Test/build signals
Lit discovery should name the suite `TypeSanitizer...` and skip unsupported OS targets. Compile substitutions should include `-fsanitize=type`.
