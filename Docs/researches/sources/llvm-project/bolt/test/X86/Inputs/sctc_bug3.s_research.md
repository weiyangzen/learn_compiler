# Research: sources/llvm-project/bolt/test/X86/Inputs/sctc_bug3.s

## Purpose
This minimal assembly fixture captures an edge case where a tail jump is followed by an apparently unreachable conditional branch. It tests that BOLT does not let dead or oddly ordered code corrupt tail-call analysis.

## Important APIs/Data Structures
The file defines `foo` and `main`. `main` contains `cmp %rdi, 0`, label `.L1`, `jmp foo`, a following `je .L1`, and `retq`. `foo` returns immediately.

## Control Flow
Architecturally, execution enters `main`, performs the compare, reaches `.L1`, and unconditionally tail-jumps to `foo`. The later `je .L1` and `retq` are not reached through fallthrough from the jump, but remain in the function body for CFG reconstruction stress.

## Dependencies
The fixture depends on x86-64 direct jump and conditional branch semantics. It has no external dependencies.

## Integration Points
BOLT integrates this through CFG construction, dead-code handling, and tail-call classification. The key point is that later bytes in the same symbol should not invalidate the terminal nature of the `jmp foo` block.

## Risks
Linear disassembly can incorrectly treat the `je` after the jump as normal successor code. That could create a false loop and prevent correct tail-call recognition.

## Test/Build Signals
Signals include successful assembly and BOLT recognizing `foo` as a separate function reached by a tail call from `main`, with no bogus fallthrough edge past the unconditional jump.
