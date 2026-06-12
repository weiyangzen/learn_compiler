# Research: sources/llvm-project/bolt/test/X86/Inputs/sctc_bug2.s

## Purpose
This assembly fixture is another conditional-tail-call bug reproducer. It stresses tail-call conversion in the presence of loops and unsigned conditional branches.

## Important APIs/Data Structures
The file defines leaf `foo` and `main`. Important labels are `.L1`, `.L2`, and `.Lend`. Branch instructions include `jne`, `jb`, and `ja`, plus a direct `jmp foo` tail call.

## Control Flow
`main` compares `%rdi` against an immediate memory-form operand, returns through `.Lend` on some paths, and uses `.L1` as the tail-call block to `foo`. `.L2` contains a loop-like branch back to itself through `ja .L2` after another comparison and zeroing of `%eax`.

## Dependencies
The fixture depends on x86-64 branch semantics and assembler acceptance of the operand forms used in the comparisons. It has no runtime library dependencies.

## Integration Points
BOLT uses it to exercise SCTC/tail-call rewriting when the CFG contains both a tail-call block and a self-looping conditional region. It integrates with branch analysis and function-boundary preservation.

## Risks
The optimizer can incorrectly redirect `.L2` edges when simplifying the tail-call path. If the `jmp foo` block is duplicated or moved, fallthrough assumptions around `.L1` and `.L2` may become invalid.

## Test/Build Signals
Signals are successful parsing/assembly and BOLT output that preserves a tail call to `foo` while keeping the conditional loop structure intact.
