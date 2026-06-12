# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/clang_llvm_roundtrip/lit.local.cfg

## Purpose
Local lit gate for clang/LLVM roundtrip debuginfo tests.

## Important APIs/Data Structures
Uses `config.available_features`, `config.is_msvc`, and `config.unsupported`.

## Control Flow
If native execution is unavailable or MSVC mode is active, lit marks the directory unsupported because these tests need DWARF.

## Dependencies
Depends on parent lit feature detection.

## Integration Points
Prevents DWARF-specific roundtrip tests from running under incompatible host/compiler modes.

## Risks
Overly broad gating can hide valid configurations; too narrow gating can run tests where DWARF is unavailable.

## Test/Build Signals
Test signal is lit enabling the directory only for native non-MSVC setups.
