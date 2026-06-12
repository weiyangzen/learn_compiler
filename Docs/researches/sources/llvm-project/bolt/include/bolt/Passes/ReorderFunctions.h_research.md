# Research: sources/llvm-project/bolt/include/bolt/Passes/ReorderFunctions.h

## Purpose
Declares the function reordering pass for streaming and locality. It orders functions by execution count, HFSort/CDSort/Pettis-Hansen/random algorithms, or a user-supplied order file.

## Important APIs/Data Structures
`ReorderFunctions` owns a `BinaryFunctionCallGraph`. `ReorderType` enumerates supported modes. Private helpers reorder according to clusters, assign order from a file, and print stats. Static `readFunctionOrderFile()` reads user order names.

## Control Flow
`runOnFunctions()` builds or uses call graph/profile data, selects a reordering strategy, optionally assigns fixed user-order indices first, then assigns layout indices to remaining functions and reports cluster/address statistics.

## Dependencies
Depends on `BinaryFunctionCallGraph`, `BinaryPasses.h`, LLVM `DenseSet`, HFSort `Cluster`, profile counts, and optional order-file IO.

## Integration Points
Consumes clusters from `HFSort.h` and feeds the global function layout used by emission, long-jump relaxation, huge-page placement, and code-section splitting.

## Risks
User order files can reference missing or duplicate functions. Profile-poor call graphs reduce HFSort quality. Reordering affects branch distances and can force stub insertion later.

## Test/Build Signals
Signals include expected function layout indices, successful order-file parsing, cluster stats, and stable emitted function order for each `ReorderType`.
