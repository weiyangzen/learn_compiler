# Research: sources/llvm-project/clang/test/SemaCXX/reinterpret-fn-obj-pedantic.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/reinterpret-fn-obj-pedantic.cpp`
Pedantic-mode test that function-pointer/object-pointer casts via `reinterpret_cast` are accepted only as an extension and warn both directions. Symbols are minimal: `fnptr`, `fp`, and `vp`. Integration role is extension diagnostics in cast semantics; ABI/tooling relevance is obvious because it touches representation-converting casts.
