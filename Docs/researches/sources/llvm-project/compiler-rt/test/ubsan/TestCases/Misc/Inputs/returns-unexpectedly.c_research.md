# Research: sources/llvm-project/compiler-rt/test/ubsan/TestCases/Misc/Inputs/returns-unexpectedly.c
## Purpose
Provides an auxiliary source used by adjacent UBSan misc tests, not a standalone lit test, to model a DSO or unexpected-return behavior.

## Important APIs and Data Structures
- Functions/callbacks: `returns_unexpectedly`.

## Control Flow
- The file exposes helper/callback functions (`returns_unexpectedly`) that are invoked directly by the test body or by the sanitizer runtime.

## Dependencies
- No explicit source-level dependencies beyond the compiler-rt lit harness are visible in this file.

## Integration Points
- Integrates with the main UBSan lit suite through `%clang`/`%clangxx` substitutions from `lit.common.cfg.py` and runtime behavior controlled by `UBSAN_OPTIONS`.

## Risks
- The main risk is overfitting to current compiler-rt diagnostic formatting or to target-specific behavior not expressed in the lit directives.

## Test and Build Signals
- No direct `RUN:` line is present; build/test signal comes from inclusion by adjacent tests or from lit/CMake loading this configuration.
