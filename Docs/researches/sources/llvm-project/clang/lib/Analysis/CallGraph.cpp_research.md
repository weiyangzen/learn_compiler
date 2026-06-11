# Research: sources/llvm-project/clang/lib/Analysis/CallGraph.cpp

Source group: `group-004844-446e6188af78`
Grouped report: `Docs/researches/groups/group-004844-446e6188af78_research.md`

## `sources/llvm-project/clang/lib/Analysis/CallGraph.cpp`
- Purpose: builds an AST-based call graph over declarations with bodies, including ordinary calls, block calls, constructor calls, `operator new`, default args/inits, lambdas, and limited ObjC message resolution.
- Important symbols: `CGBuilder` is a `StmtVisitor` that finds call sites; `getDeclFromCall()` resolves direct callees and block invokes; `addCalledDecl()` inserts graph edges; `CallGraph::includeInGraph()` and `includeCalleeInGraph()` filter nodes; `getOrInsertNode()` canonicalizes non-ObjC decls and attaches all nodes to `Root`.
- Dependencies: consumes Clang AST declarations/expressions, uses LLVM graph traits/postorder traversal/statistics, and relies on `CallGraphNode` storage from the public analysis header.
- Integration role: provides a translation-unit-local call graph for analyses and visualization, complementary to CFG-level intraprocedural flow modeling.
- Risks/limitations: it is AST-based and conservative. Indirect calls are mostly unresolved except for simple block calls; ObjC resolution only looks up private methods on the statically known receiver interface in the same translation unit; dependent function templates are skipped until instantiation.
- Study notes: `Root` is a synthetic supernode ensuring all discovered functions remain reachable for traversal/printing; constructor member initializers are visited explicitly after body traversal, which matters for C++ call coverage.
