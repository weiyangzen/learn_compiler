# Research: sources/llvm-project/libunwind/test/floatregister.pass.cpp

## Purpose

This test verifies that AArch64 floating-point DWARF register numbers are accepted and interpreted during unwinding.

## Important APIs and Data Structures

It uses `_Unwind_Backtrace`, `_Unwind_GetIP`, `FUNC_BOUNDS_DECL`, `FUNC_ATTR`, `FUNC_START`, and `FUNC_END`. Inline CFI references DWARF registers 64, 65, 66, 94, and 95 for AArch64 V registers.

## Control Flow

`main_func` calls `foo`, which emits CFI describing V0 saved at CFA, V1 and V31 undefined, and V2 restored from V30. It then invokes `_Unwind_Backtrace`; the callback exits successfully when the IP enters `main_func`'s linker-provided bounds.

## Dependencies

The test requires AArch64 and excludes Windows. Apple system libunwind is expected-fail. It depends on the helper header for function bounds and on assembler support for the CFI directives.

## Integration Points

It exercises DWARF float-register handling in libunwind and validates callback backtracing through a frame with nontrivial FP register rules.

## Risks

The test validates acceptance and traversal, not actual floating-value restoration. Register-number mapping errors or helper section-bound issues can cause false failures.

## Test and Build Signals

Passing exits via `_Exit(0)` from the callback after reaching `main_func`. Falling through returns `-2` and fails.
