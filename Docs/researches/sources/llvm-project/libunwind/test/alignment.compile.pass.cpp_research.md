# Research: sources/llvm-project/libunwind/test/alignment.compile.pass.cpp

## Purpose

This compile-time test verifies ABI-required alignment for unwind exception objects.

## Important APIs and Data Structures

It checks `_Unwind_Control_Block` for ARM EHABI and `_Unwind_Exception` for the Itanium-style ABI. It defines `MaxAligned` with maximal compiler alignment for comparison outside EHABI.

## Control Flow

There is no runtime behavior. `static_assert` validates that EHABI control blocks are 8-byte aligned or that `_Unwind_Exception` is maximally aligned.

## Dependencies

The test depends on `<unwind.h>`, `_LIBUNWIND_ARM_EHABI`, and compiler support for `__attribute__((__aligned__))`.

## Integration Points

It protects the public unwind ABI layout exposed by libunwind headers and consumed by exception runtimes.

## Risks

Alignment regressions can break exception object placement, especially across language runtimes or stack allocation. The non-EHABI check depends on the compiler's definition of maximal alignment.

## Test and Build Signals

Passing means compilation succeeds. Any assertion failure is a header/ABI regression and prevents the test from compiling.
