# Research: sources/llvm-project/bolt/test/X86/Inputs/tailcall_traps.s

## Purpose
This assembly fixture tests tail-call handling for both indirect and direct jumps in very small functions. It includes a direct jump to a function that lacks CFI setup, making boundary handling important.

## Important APIs/Data Structures
The visible symbols are `foo`, `bar`, and `moo`. `foo` contains `jmpq *%rax`, an indirect tail jump. `bar` contains `jmp moo`, a direct tail jump. `moo` contains a single `nop` and no explicit return.

## Control Flow
`foo` transfers control to the address in `%rax` and does not return locally. `bar` transfers control to `moo`. `moo` executes `nop`; any subsequent behavior depends on surrounding bytes or test harness interpretation, which is part of the trap-like edge case.

## Dependencies
The file depends on x86-64 indirect and direct jump semantics and BOLT's CFI/function-boundary parser. There are no external library calls.

## Integration Points
BOLT integrates this input with tail-call classification, indirect branch handling, and trap/no-return edge modeling. The `.cfi_startproc`/`.cfi_endproc` directives around `foo` and `bar` provide unwind boundaries for functions that do not have local returns.

## Risks
The indirect `jmpq *%rax` can be mistaken for a normal computed branch inside `foo`, while `bar` can be merged into `moo`. The lack of a `ret` in `moo` can expose assumptions that every function has a conventional return.

## Test/Build Signals
Signals include successful assembly, BOLT recognizing `foo` and `bar` as functions with tail exits, and no crash or invalid CFG when processing `moo` without a local return.
