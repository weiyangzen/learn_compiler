# Research: sources/llvm-project/bolt/test/X86/Inputs/sctc_bug.s

## Purpose
This assembly fixture captures a simplified conditional-tail-call bug case. It combines floating-point comparison branches with a tail jump to `foo`.

## Important APIs/Data Structures
The file defines `foo` and `main`. `main` uses `movsd`, `ucomisd`, `jp`, `jne`, and `jmp foo`. `foo` is a leaf function returning immediately.

## Control Flow
`main` compares double values loaded from offsets of `%rdi` and `%rsi`. If the comparison is unordered or not equal, it branches to `.Lend`, zeroes `%eax`, and returns. If the values compare equal and ordered, it tail-jumps to `foo`.

## Dependencies
The file depends on SSE floating-point comparison semantics, x86-64 conditional branches, and BOLT recognition of a direct jump to another function as a tail call. There are no external symbols.

## Integration Points
This input integrates with BOLT's SCTC or tail-call conversion logic, especially where multiple conditional exits guard a tail call. It also touches CFG construction around floating-point unordered branches.

## Risks
Optimizing branch sequences around `jp` and `jne` can invert NaN behavior. Misclassifying the final `jmp foo` as local control flow can merge `foo` into `main`.

## Test/Build Signals
Signals include correct assembly, separate `foo` and `main` after BOLT processing, and preserved branch behavior for unordered and unequal comparisons.
