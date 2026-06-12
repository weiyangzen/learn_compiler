# Research: sources/llvm-project/bolt/test/X86/Inputs/sctc_bug4.s

## Purpose
This assembly fixture is a larger SCTC/tail-call bug reproducer with several conditional fast exits and one tail call to `dummy`. It stresses branch relaxation and tail-call classification in a multi-exit function.

## Important APIs/Data Structures
The visible functions are `dummy`, `test_func`, and `main`. `test_func` uses labels `.LFT22210`, `.LFT22211`, `.LFT22212`, `.LFT22213`, `.LFT22214`, `.Ltmp88386`, `.Ltmp88387`, and `.Ltmp88388`. The tail-call point is `.LFT22213: jmp dummy`.

## Control Flow
`test_func` computes several range checks from `%rsi`, returning through fast paths that load, xor, multiply, or compute constants. If `%rsi` is above `0x20`, control reaches `.LFT22213` and tail-jumps to `dummy`; otherwise it computes a constant/xor path and optionally multiplies before returning. `main` simply returns zero.

## Dependencies
The file depends on x86-64 integer arithmetic, range-branch semantics, direct interprocedural jumps, and BOLT's ability to preserve function boundaries. There are no external library dependencies.

## Integration Points
This fixture integrates with BOLT's SCTC logic, block layout, branch relaxation, and tail-call edge recording. Multiple early returns combined with one tail call provide coverage for CFGs that are not simple call wrappers.

## Risks
Moving blocks can change which conditional branches reach the tail-call block. Misclassifying `.LFT22213` as a local jump target rather than a tail call can merge `dummy` into `test_func`.

## Test/Build Signals
Signals include successful assembly, separate symbols for `dummy`, `test_func`, and `main`, and BOLT CFG output preserving all return paths plus the tail-call edge to `dummy`.
