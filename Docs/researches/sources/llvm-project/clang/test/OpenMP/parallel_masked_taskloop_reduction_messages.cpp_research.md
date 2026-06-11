# Research: sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_reduction_messages.cpp

Source group: `group-005897-d6dd242b206a`
Grouped report: `Docs/researches/groups/group-005897-d6dd242b206a_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_reduction_messages.cpp`
Purpose: exhaustive reduction diagnostics for `parallel masked taskloop`, analogous to the plain `parallel masked` reduction test but with taskloop-specific rules. It adds task-oriented constraints like addressable reduction items (`S7` bit-field case), allocator warnings for thread-trait allocators, `nogroup` incompatibility with `reduction`, and the same broad matrix of parser recovery, allowed identifiers, version-gated operator support, incomplete/const/threadprivate/shared items, and object-identity checks. Integration role: this is a core Sema contract for taskloop reductions across OpenMP versions; risk is very high because it combines versioning, task semantics, and C++ overload/access rules in one file.
