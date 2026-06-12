# Research: sources/llvm-project/libcxx/test/libcxx/clang_tidy.sh.py

## Purpose
Defines a lit-driven clang-tidy run over libc++ source files under `libcxx/src`.

## Important APIs/Data Structures
The file is a Python-named lit shell test containing only RUN directives for `run-clang-tidy.py` with a clang-tidy binary, warnings-as-errors, source filter, and compilation database path.

## Control Flow
Lit executes the command; there is no Python code body. The run-clang-tidy tool scans sources matching `.*libcxx/src.*` quietly.

## Dependencies
Requires `has-clang-tidy`; depends on `%{libcxx-dir}`, `%{clang-tidy}`, and `%{bin-dir}` substitutions.

## Integration Points
Provides repository-wide source-level integration for libc++ custom and configured clang-tidy checks.

## Risks
Sensitive to build directory availability and clang-tidy configuration. It does not cover headers directly; that role belongs to `clang_tidy.gen.py`.

## Test/Build Signals
The test fails if clang-tidy reports any warning because warnings are treated as errors.
