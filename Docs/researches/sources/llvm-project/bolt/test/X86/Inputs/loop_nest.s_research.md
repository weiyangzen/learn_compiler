# Research: sources/llvm-project/bolt/test/X86/Inputs/loop_nest.s

## Purpose
This assembly fixture creates nested and cross-function loop-like control flow for BOLT CFG and profile handling. It includes an `FDATA` edge from `foo` back to a label in `main`, stressing unusual branch attribution.

## Important APIs/Data Structures
The visible symbols are `main` and `foo`. Important labels include `a`, `b`, `d`, `e`, `f`, `g`, `h`, `i`, and `j`, with conditional branches and a call from `b` to `foo`. The key profile datum is `# FDATA: 1 foo #i# 1 main #a# 0 1`.

## Control Flow
`main` starts with an unconditional jump to `a`; if the condition at `a` is true, execution reaches `b`, calls `foo`, and returns to the conditional region. `foo` enters at a jump to `d`, conditionally visits `e`, `f`, `j`, `h`, and `g`, and eventually returns at `i`. The structure intentionally has back edges and labels arranged in non-source order.

## Dependencies
The file depends on x86-64 branch semantics, assembler label resolution, and BOLT's profile parser for `FDATA`. It has no external library dependencies.

## Integration Points
BOLT uses this file for loop detection, CFG reconstruction, and profile attachment across unusual label placement. The cross-function `FDATA` edge is an integration point with profile import logic, because the recorded source and destination symbols differ.

## Risks
Loop detection can overmerge blocks if fallthrough and branch targets are confused. A profile edge that names a different function can be dropped, misattributed, or interpreted as a tail call, changing optimization decisions.

## Test/Build Signals
Signals include successful assembly, BOLT accepting the `FDATA` line, and CFG output that preserves separate `main` and `foo` functions while still accounting for the annotated edge.
