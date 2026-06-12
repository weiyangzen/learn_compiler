# Research: sources/llvm-project/clang-tools-extra/include-cleaner/test/lit.cfg.py

## Purpose
Configures lit shell tests for include-cleaner regression files.

## Important APIs/data structures
Uses `lit.llvm.initialize`, default substitutions, `LIT_USE_INTERNAL_SHELL`, `config.suffixes`, `config.excludes`, `ShTest`, test roots, `PATH`, and `CLANG_NO_DEFAULT_CONFIG`.

## Control flow
Initializes LLVM lit config, chooses internal shell by default unless overridden, selects `.test`, `.c`, and `.cpp` tests while excluding `Inputs`, sets source/execution roots, exposes tool directories on `PATH`, and disables clang default configs.

## Dependencies
Depends on lit, LLVM lit helpers, configured clang include-cleaner source/binary directories, and tool paths.

## Integration points
Runs the standalone tool regression tests under `check-clang-include-cleaner`.

## Risks
Shell behavior differs between lit internal and external shells. Environment path order can affect which clang/FileCheck binaries are used.

## Test/build signals
Lit discovery and successful execution of include-cleaner `.cpp` tests validate this config.
