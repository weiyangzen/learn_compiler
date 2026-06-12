# Research: sources/llvm-project/bolt/test/X86/Inputs/relaxed_tc.s

## Purpose
This assembly fixture tests relaxed tail-call handling. It contains `foo` as a function that tail-jumps to `bar`, with `main` calling `foo`.

## Important APIs/Data Structures
The visible functions are `main`, `foo`, and `bar`. `main` uses a normal `callq foo`, while `foo` contains `jmp bar` instead of `call` plus `ret`. `bar` is a leaf function that returns.

## Control Flow
`main` saves a scratch register, calls `foo`, sets `%eax` to one, restores, and returns. `foo` immediately transfers control to `bar` by jump. `bar` returns directly to `main`'s caller through the return address originally pushed by `main`'s call to `foo`.

## Dependencies
The file depends on x86-64 call/return semantics and BOLT recognizing a terminal jump to another function as a tail call. There are no external library calls.

## Integration Points
BOLT integrates this input through function boundary detection, tail-call edge classification, and call graph construction. The "relaxed" aspect is that a direct jump across function symbols must be accepted as valid interprocedural control flow.

## Risks
Treating `jmp bar` as an intra-function branch can merge `foo` and `bar`. Treating it as an ordinary fallthrough or missing tail call can break call graph profile and layout decisions.

## Test/Build Signals
Signals include successful assembly, BOLT preserving three separate functions, and CFG/call graph output that records `foo` tail-calling `bar`.
