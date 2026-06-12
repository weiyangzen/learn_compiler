# Research: sources/llvm-project/libclc/test/AMDGPU/lit.local.cfg

## Purpose
Disables the AMDGPU libclc test subtree unless the root lit configuration reports AMDGPU target support.

## Important APIs/Data Structures
- The important surface is the declarations or configuration effects produced when the file is included or loaded.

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
