# Research: sources/llvm-project/bolt/lib/Passes/CacheMetrics.cpp

## Purpose
`CacheMetrics.cpp` implements reporting utilities for instruction-cache and layout metrics over emitted binary functions. It estimates hot-code footprint, i-TLB hit ratio, and TSP fall-through score.

## Important APIs/Data Structures
- `CacheMetrics::printAll(raw_ostream &, const BinaryFunctionListType &)` is the public reporting entry point.
- `extractBasicBlockInfo` builds maps from `BinaryBasicBlock *` to output/input addresses and sizes.
- `calcTSPScore` computes weighted fall-through count over profiled CFG edges.
- `extractFunctionCalls` builds a callee-to-callers map from direct call instructions.
- `expectedCacheHitRatio` estimates i-TLB hit ratio using page hotness and call distances.
- Local constants `ITLBPageSize` and `ITLBEntries` parameterize the model.

## Control Flow
`printAll` counts functions, profiled functions, hot functions, blocks, and hot blocks while tracking total and hot address ranges. It prints hot-code size as a fraction of total code and huge pages. It then extracts block address/size maps, computes expected i-TLB hit ratio from call graph/page sampling, and computes TSP score from fall-through edge counts.

## Dependencies
The file depends on `BinaryFunction`, `BinaryBasicBlock`, `BinaryContext`, `MCPlusBuilder` call recognition, jump/profile metadata, and LLVM formatting/raw streams.

## Integration Points
This utility is used after output addresses/sizes are known or approximable. It bridges function ordering, block layout, call graph hotness, and user-facing cache diagnostics.

## Risks
- The i-TLB model is heuristic and comments note empirical constants; it should not be treated as exact hardware simulation.
- Non-simple functions in non-relocation mode use input ranges/original sizes, which may differ from final emission if assumptions are broken.
- Direct calls without symbols, recursive calls, zero-count calls, and missing functions are ignored.
- Division by small totals is guarded in TSP but not every printed percentage has explicit empty-input handling.

## Test/Build Signals
Tests should compare expected output for small synthetic layouts: known fall-through edges, page-local versus cross-page calls, profiled versus unprofiled functions, and hot section footprint. Build coverage is through `LLVMBOLTPasses`.
