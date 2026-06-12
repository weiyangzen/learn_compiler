# Research: sources/llvm-project/bolt/include/bolt/Passes/Inliner.h

## Purpose
Declares BOLT's binary inlining infrastructure for small or otherwise suitable callees. It classifies callees, finds call sites, and splices callee instructions into callers while tracking size and dynamic-call benefits.

## Important APIs/Data Structures
`InliningType` distinguishes no inlining, tail-call-only inlining, and any-call inlining. `InliningInfo` stores type plus resulting sizes. `Inliner` stores candidate info by `BinaryFunction`, total bytes inlined, dynamic calls eliminated, inlined site count, call instruction sizes, and modified functions.

## Control Flow
`runOnFunctions()` determines instruction sizes, finds candidates, then visits functions to inline suitable calls. `inlineCall()` returns the continuation block and iterator after splicing callee code at a call site.

## Dependencies
Depends on `BinaryPasses.h`, `BinaryFunction` layout/instruction mutation, call classification, and target-specific call/tail-call size information.

## Integration Points
Runs as a transformation pass in the optimization pipeline and marks modified functions for printing. Inlined code affects subsequent CFG, layout, profile, and register/stack analyses, so downstream analyses must be recomputed.

## Risks
Binary inlining must preserve control flow, relocations, CFI, and profile semantics without source-level IR. Size estimates can be negative or positive, and incorrect tail-call handling can break returns or fallthrough.

## Test/Build Signals
Signals include nonzero call-site and dynamic-call elimination counters, accurate size accounting, modified function dumps showing spliced callee code, and no broken CFG after inlining.
