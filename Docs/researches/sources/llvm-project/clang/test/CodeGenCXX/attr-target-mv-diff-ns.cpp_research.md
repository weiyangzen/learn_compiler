# Research: sources/llvm-project/clang/test/CodeGenCXX/attr-target-mv-diff-ns.cpp

Source group: `group-005780-b375d46c8798`
Grouped report: `Docs/researches/groups/group-005780-b375d46c8798_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/attr-target-mv-diff-ns.cpp`
- Purpose: ensures target multiversioning keeps namespace-separated overload families distinct.
- Important symbols/config: global `foo(int)` and `ns::foo(int)` each have `sse4.2`, `arch=sandybridge`, `arch=ivybridge`, and `default` variants. `bar()` must call the correct resolver/ifunc for each namespace-scoped function.
- Dependencies/integration: name mangling, MV resolver generation, and ABI differences between Itanium ifunc and Windows resolver wrappers.
- Risks: protects against accidental cross-family merging keyed only by unqualified name/signature. Good file for symbol-identity rules in MV clustering.
