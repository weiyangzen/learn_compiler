# Research: sources/llvm-project/libclc/test/lit.cfg.py

## Purpose
Defines libclc lit test discovery, target feature calculation, tool substitutions, and libclc-specific command substitutions.

## Important APIs/Data Structures
- Important visible symbols and knobs include functions/helpers: `calculate_arch_features`.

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
