# Research: sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/DependencyGraph.h

Source group: `group-006248-10661c8c3b9e`
Grouped report: `Docs/researches/groups/group-006248-10661c8c3b9e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/DependencyGraph.h`
- Purpose: declares the dependency graph used by the Sandbox Vectorizer scheduler, including explicit memory-dependence nodes and dynamic graph maintenance callbacks.
- Important symbols: `DGNode`, `MemDGNode`, `PredIterator`, `MemDGNodeIntervalBuilder`, `DependencyGraph`, `DGNodeID`, `DependencyType`.
- Dependencies/config: built on SandboxIR `Instruction`, `IntrinsicInst`, `Context` callbacks, LLVM AA (`BatchAAResults`), and generic `Interval`.
- Integration role: canonical scheduling/legality substrate for Sandbox Vectorizer; it tracks def-use plus memory/ordering dependencies and updates itself as SandboxIR mutates.
- Risks: callback-driven incremental maintenance is subtle; moves/erases/set-use operations must keep node chains and unscheduled-successor counts coherent. Memory dependencies are partially implicit/partially explicit, and some control/other dependencies are treated specially.
- Study notes: `DGNode::isMemDepNodeCandidate` is a key filter; the graph distinguishes memory-affecting instructions from regular nodes to save memory while still modeling alias/order constraints.
