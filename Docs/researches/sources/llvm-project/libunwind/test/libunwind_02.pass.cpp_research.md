# Research: sources/llvm-project/libunwind/test/libunwind_02.pass.cpp

## Purpose

This test validates `_Unwind_Backtrace` across many deliberately preserved stack frames.

## Important APIs and Data Structures

It uses `_Unwind_Backtrace`, `_Unwind_Context`, `_Unwind_Reason_Code`, and a callback counter. Constants define an expected minimum of 50 frames and an upper bound of 100.

## Control Flow

Mutually recursive noinline functions `test1` and `test2` count down from 50 while avoiding obvious tail recursion. At the base case they call `test_backtrace`, whose callback counts frames and aborts if too many are visited; the test aborts if fewer than 50 frames are observed. `main` also asserts the arithmetic total.

## Dependencies

The test depends on compiler honoring noinline sufficiently and not optimizing away the mutual recursion. It is expected-fail under MSAN and a noted picolibc/older-clang combination.

## Integration Points

It exercises the `_Unwind_Backtrace` API over deep stacks and the unwinder's ability to repeatedly step without looping.

## Risks

Compiler optimization changes can alter frame count. Platform startup frames are intentionally not relied on, but overly aggressive tail-call optimization would invalidate the test shape.

## Test and Build Signals

Passing means at least 50 frames are counted, no more than 100 are visited, and the recursion sum equals 1275.
