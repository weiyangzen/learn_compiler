# Research: sources/llvm-project/bolt/include/bolt/Passes/TailDuplication.h

## Purpose
Declares a tail duplication pass that copies successor blocks after predecessors to remove unconditional branches and improve I-cache locality, balanced against code-size growth.

## Important APIs/Data Structures
`TailDuplication` tracks modified functions, duplicated block/byte counts, dynamic counts, and propagation deletion counts. It defines caller-saved/register-use helpers, constant/copy propagation, cache scoring, duplication strategies, and `DuplicationMode` values.

## Control Flow
For each function, the pass identifies jump-to-tail patterns, chooses moderate/aggressive/cache-aware duplication candidates, duplicates blocks after the predecessor, updates CFG/layout, and may run constant/copy propagation over the formed block sequence.

## Dependencies
Depends on `BinaryPasses.h`, `BinaryBasicBlock`, profile counts, target register semantics, code emitter size estimates, and branch/cache scoring parameters.

## Integration Points
Runs with layout optimizations and can create new blocks that affect later branch relaxation, profile accounting, and dataflow analyses. Cache-aware mode uses instruction sizes from an `MCCodeEmitter`.

## Risks
Excess duplication can hurt I-cache or code size. Propagation must respect register overwrite/use semantics, especially across calls and caller-saved registers.

## Test/Build Signals
Signals include duplicated block/byte counters, removed unconditional branches, cache-score improvement in cache mode, and unchanged behavior after propagation/deletion.
