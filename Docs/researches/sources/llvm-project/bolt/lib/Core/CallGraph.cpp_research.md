# Research: sources/llvm-project/bolt/lib/Core/CallGraph.cpp

## Purpose
`CallGraph.cpp` implements the generic weighted call graph storage used by BOLT. It provides low-level node creation, arc insertion/weight accumulation, normalized edge weights, sample adjustment, and custom hashing for directed arcs.

## Important APIs/Data Structures
- `CallGraph::Node`: stores function/code size, sample count, successor node IDs, and predecessor node IDs.
- `CallGraph::Arc`: directed edge keyed by source/destination node IDs with `Weight`, `NormalizedWeight`, and `AvgCallOffset`.
- `CallGraph::Arc::Hash::operator()`: hashes an arc by `(src, dst)` using either standard hashing or optimized integer pair hashing.
- `CallGraph::addNode(uint32_t Size, uint64_t Samples)`: appends a node and returns its ID.
- `CallGraph::incArcWeight(NodeId Src, NodeId Dst, double W, double Offset)`: inserts or updates an edge, accumulates weight and weighted call offset, and updates predecessor/successor adjacency lists on first insertion.
- `CallGraph::normalizeArcWeights()`: computes each incoming arc's normalized weight relative to callee samples and converts accumulated weighted offsets into average offsets.
- `CallGraph::adjustArcWeights()`: raises node sample counts when incoming edge weight exceeds existing samples.
- Local hash helpers use SSE4.2 `crc32q` on x86_64 non-MSVC builds when available, otherwise Thomas Wang-style integer mixing.

## Control Flow
Arc insertion is incremental. `incArcWeight` asserts the call offset is within the source node size, attempts to insert an `Arc` into the arc set, and either accumulates weight/offset for an existing arc or records adjacency links for a new arc.

Normalization walks all nodes as callees, then all predecessor callers for each callee. It finds the corresponding arc, divides arc weight by callee samples, divides accumulated weighted offsets by total weight when positive, and asserts the resulting average call offset remains within caller size.

Sample adjustment walks the same incoming-edge structure and computes total incoming weight per node. If incoming weight is greater than the node's current samples, the node sample count is raised to match, preventing obviously undercounted callees from having samples below observed call traffic.

## Dependencies
- Depends on `bolt/Core/CallGraph.h` for class declarations and container choices.
- Used by `BinaryFunctionCallGraph.cpp`, which maps `BinaryFunction` objects onto generic call graph nodes and fills edges from callsites.
- Uses target/compiler preprocessor checks for optional SSE CRC hashing and otherwise standard C++/LLVM-supported integer operations.

## Integration Points
- Provides the reusable graph substrate for BOLT callgraph-based layout and analysis algorithms.
- `BinaryFunctionCallGraph::addNode` delegates to `CallGraph::addNode`; `buildCallGraph` delegates edge accumulation to `incArcWeight`.
- `normalizeArcWeights` and `adjustArcWeights` are intended as post-processing steps after all edges are inserted and before consumers interpret normalized edge strengths.

## Risks
- `normalizeArcWeights` divides by `Func.samples()` without a local zero guard; callers must ensure sample counts are nonzero or adjusted before normalization for nodes with incoming arcs.
- `incArcWeight` stores weighted offsets until normalization. Consumers reading `AvgCallOffset` before normalization would see an accumulated value, not an average.
- Adjacency lists are only updated on first insertion, while duplicate arcs accumulate in the set. This is correct only if arc equality/hash are stable and keyed solely by source/destination.
- SSE inline assembly path is architecture/compiler-specific; fallback exists, but hash distribution/performance can differ by build target.

## Test/Build Signals
- Built into `LLVMBOLTCore`.
- Unit-style signals include adding duplicate arcs and observing accumulated weights, predecessor/successor adjacency added once, normalized weights/average offsets after normalization, and sample count increases after `adjustArcWeights`.
- Debug builds assert call offsets and normalized average offsets do not exceed source node size.
