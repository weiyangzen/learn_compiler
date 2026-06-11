# Research: sources/llvm-project/clang/lib/AST/InheritViz.cpp

Source group: `group-004832-e78fde4d06ff`
Grouped report: `Docs/researches/groups/group-004832-e78fde4d06ff_research.md`

## `sources/llvm-project/clang/lib/AST/InheritViz.cpp`
- Purpose: implements `CXXRecordDecl::viewInheritance`, which emits a Graphviz DOT graph for a class inheritance hierarchy and launches graph display.
- Important symbols: internal `InheritanceHierarchyWriter`, `WriteGraph`, `WriteNode`, `WriteNodeReference`, and `CXXRecordDecl::viewInheritance`.
- Dependencies: uses `ASTContext`, `CXXRecordDecl`, `QualTypeOrdering`, LLVM filesystem/temp-file helpers, `raw_fd_ostream`, DOT string escaping, and `DisplayGraph`.
- Integration role: this is a developer/debugging visualization aid rather than semantic infrastructure; it traverses base classes from a root record and encodes virtual vs non-virtual inheritance with unique node IDs and dashed edges.
- Risks: node identity for non-virtual bases depends on `DirectBaseCount`, so understanding repeated direct-base nodes requires the counter scheme; traversal assumes canonical `RecordType` access succeeds; external `dot`/viewer availability is implicit in `DisplayGraph`.
- Study notes: the interesting design choice is that virtual bases are deduplicated globally via `KnownVirtualBases`, while non-virtual bases can appear multiple times through separate direct-base counts.
