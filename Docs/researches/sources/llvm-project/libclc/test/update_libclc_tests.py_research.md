# Research: sources/llvm-project/libclc/test/update_libclc_tests.py

## Purpose
Updates libclc `.cl` FileCheck assertions for a selected architecture by temporarily expanding lit substitutions.

## Important APIs/Data Structures
- Important visible symbols and knobs include functions/helpers: `find_cl_files`, `replace_in_file`, `revert_in_file`, `file_requires_feature`, `process_file`, `main`.

## Control Flow
Python/lit evaluates the file top to bottom, derives configuration or command-line state, and mutates the lit configuration object or target test files accordingly.

## Dependencies
- Depends on LLVM lit, clang/tool substitutions, configured libclc build variables, and target feature data from the surrounding test harness.

## Integration Points
- Integrated by the libclc CMake/lit pipeline and the `check-libclc` target.

## Risks
Main risks are stale target-feature names, missing LLVM tools, and substitutions that do not match the configured target triple or CPU.

## Test/Build Signals
- Run or configure `check-libclc`; valid signals are correct lit discovery, target features, substitutions, and FileCheck update behavior.
