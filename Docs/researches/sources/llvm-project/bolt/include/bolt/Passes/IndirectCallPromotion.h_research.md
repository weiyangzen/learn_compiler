# Research: sources/llvm-project/bolt/include/bolt/Passes/IndirectCallPromotion.h

## Purpose
Declares the indirect call promotion pass. It uses branch profile data to rewrite hot indirect call or jump-table sites into explicit target tests and direct calls/jumps, improving prediction and enabling load elimination.

## Important APIs/Data Structures
`IndirectCallPromotion` owns statistics for total calls, indirect calls/jumps, optimized sites, load elimination, and index-based jump-table promotion. Nested `Location` and `Callsite` capture source/target symbols or addresses, mispredicts, branch counts, and jump-table indices. Helper types describe method symbols, jump table targets, and symbol targets.

## Control Flow
For each profiled eligible function, the pass discovers call targets, checks promotion thresholds and mispredict thresholds, resolves target symbols or vtable method info, emits comparison/direct-call snippets, rewrites the original block, and fixes the CFG with newly created blocks.

## Dependencies
Depends on `BinaryPasses.h`, branch profile data (`IndirectCallProfile`), jump table metadata, `MCPlusBuilder` code-generation snippets, function symbols, and CFG mutation support.

## Integration Points
Consumes profile data loaded by BOLT profile readers and produces CFG/layout changes visible to later passes. `shouldOptimize()` limits the pass to simple, profiled functions without unknown control flow.

## Risks
Profile staleness can promote the wrong target and add overhead. CFG repair must handle tail calls and jump tables precisely. Vtable/load elimination relies on recognizing the target-fetch sequence without corrupting live registers.

## Test/Build Signals
Signals include promoted indirect callsite counts, direct-call blocks in disassembly, correct fallbacks to original indirect calls, no promotion for unknown-control-flow functions, and preserved branch counts after CFG rewrite.
