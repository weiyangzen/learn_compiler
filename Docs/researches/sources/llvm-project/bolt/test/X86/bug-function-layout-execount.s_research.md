# Research: sources/llvm-project/bolt/test/X86/bug-function-layout-execount.s

## Purpose
This test verifies that BOLT's function reordering by execution count sorts functions in descending profile count.

## Important APIs/Data Structures
The relevant symbols are `main`, `func1`, `func2`, `func3`, `func4`, and `func5`. Each function has an `FDATA` execution count attached to its entry.

## Control Flow
`main` calls `func1` and returns; the other functions are trivial `retq` bodies. The behavioral control flow is intentionally simple so ordering decisions are driven only by profile counts.

## Dependencies
The test requires x86-64 Linux with asserts, `llvm-mc`, `link_fdata`, `%clang`, `llvm-bolt`, and `FileCheck`.

## Integration Points
It targets the `reorder-functions=exec-count` pass and the hfsort debug trace emitted under `-v=2 --debug-only=hfsort`.

## Risks
Misinterpreting counts, ignoring zero-sized/trivial functions, or using lexical/object order as a tiebreaker too early would produce the wrong hot-function trace.

## Test/Build Signals
`FileCheck` expects the pass to print `func2 (1500)`, `func1 (500)`, `main (400)`, `func5 (110)`, `func3 (100)`, and `func4 (99)` in that exact order.

