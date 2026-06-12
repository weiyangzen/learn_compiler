# Research: sources/llvm-project/bolt/lib/Core/BinaryFunctionCallGraph.cpp

## Purpose
`BinaryFunctionCallGraph.cpp` builds a `CallGraph` whose nodes are BOLT `BinaryFunction` objects and whose edges represent direct or profiled indirect call sites. It is used by BOLT passes that need call relationships, traversal order, function hotness/size information, and call-edge weights for layout or analysis.

## Important APIs/Data Structures
- `BinaryFunctionCallGraph::addNode(BinaryFunction *, uint32_t Size, uint64_t Samples)`: extends generic `CallGraph::addNode`, records node-to-function and function-to-node maps.
- `BinaryFunctionCallGraph::buildTraversalOrder()`: builds a postorder/topological-like traversal over call graph successors using an explicit DFS stack and node visit states.
- `buildCallGraph(BinaryContext &, CgFilterFunction, bool CgFromPerfData, bool IncludeSplitCalls, bool UseFunctionHotSize, bool UseSplitHotSize, bool UseEdgeCounts, bool IgnoreRecursiveCalls)`: main graph construction entry point.
- Data tracked during construction includes total callsites, unprocessed callsites, invalid-profile callsites, fallback count, recursive call count, function sizes, node samples, edge weights, and average call offsets.
- Indirect call profile data uses `IndirectCallSiteProfile`/`IndirectCallProfile` annotations and `BinaryFunction::getAllCallSites`.

## Control Flow
`buildCallGraph` starts by defining a function-size policy. For split functions it can use estimated hot size, either considering split status or hot execution counts; otherwise it uses full estimated size.

The local `lookupNode` lazily creates graph nodes. New nodes use the selected size and `BinaryFunction::getKnownExecutionCount` as samples. Functions without profile data get zero samples, which keeps them out of hot placement decisions even if they are reached from hot call sites.

The builder walks `BC.getBinaryFunctions()`, skips functions rejected by the caller-provided filter, creates a source node, and then records calls. The local `recordCall` maps destination symbols back to `BinaryFunction` objects, filters destination functions, optionally ignores recursive calls, adjusts edge weight according to profile validity and `UseEdgeCounts`, and calls `Cg.incArcWeight`.

Callsite discovery has two modes. If a function profile is invalid and direct perf fallback is requested, it consumes `Function->getAllCallSites()` directly, bounding call offsets by function size. Otherwise it walks layout blocks, optionally skips split blocks, computes whether each instruction should contribute to function-size offset accounting, extracts call target/count pairs from direct call targets or indirect call-site profile annotations, and records each target.

At the end it prints construction statistics under debug/verbosity, optionally dumps DOT output through `Cg.printDot`, and returns the populated graph.

## Dependencies
- Depends on `BinaryFunctionCallGraph.h`, `CallGraph` base behavior, `BinaryContext`, `BinaryFunction`, `BinaryBasicBlock`, `FunctionLayout`, and `MCPlusBuilder` call classification/annotations.
- Uses LLVM command-line options and `NamedRegionTimer` for timing.
- Relies on `BinaryFunction` CFG/layout/profile data already being available; the block walk assumes call instructions and count annotations have been established by earlier analysis/profile stages.
- Uses `CallGraph.cpp` for node/arc storage, edge accumulation, and later normalization/adjustment behavior.

## Integration Points
- Integrated with BOLT's callgraph-based function ordering and analysis passes through `buildCallGraph`.
- The filter callback lets callers exclude ignored, cold, non-simple, or otherwise unsuitable functions without embedding policy in this file.
- `DumpCGDot` exposes graph visualization for diagnostics, using function print names as DOT node labels.
- Edge offsets come from instruction-size accumulation and are consumed by generic `CallGraph` arc fields such as average call offset.

## Risks
- Functions with invalid profiles may mix CFG-derived fallback and perf-derived callsites depending on flags; stale or missing profile data can change graph weights significantly.
- Unknown call targets are counted as unprocessed and do not create graph nodes, so indirect-call profile symbol quality directly affects graph completeness.
- Recursive calls are detected only when destination function equals source function; mutually recursive cycles remain graph cycles and are handled by traversal status rather than collapsed SCCs.
- `Offset` can be bounded for perf fallback but relies on code-size computation in CFG walk; mismatches with split/hot size policy affect average call offset and the assertion in `CallGraph::incArcWeight`.
- Zero samples for unprofiled callees is an intentional policy but may surprise consumers expecting incoming hot calls to imply callee hotness.

## Test/Build Signals
- Built into `LLVMBOLTCore` and depends on the generic `CallGraph` implementation.
- Test signals include stable node/edge counts under `-v`, correct DOT output from `--dump-cg`, and expected behavior for direct calls, indirect-call profile annotations, split-function call filtering, recursive-call filtering, and stale-profile fallback.
- Debug builds assert that node IDs match function-vector positions and that looked-up function mappings are present during traversal.
