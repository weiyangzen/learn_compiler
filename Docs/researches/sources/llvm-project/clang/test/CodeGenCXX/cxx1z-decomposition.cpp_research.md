# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx1z-decomposition.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx1z-decomposition.cpp`
Purpose: covers structured bindings for aggregates, tuple-like types, arrays, vectors, complex numbers, statics, globals, and bitfields. Important symbols are `A/B/C/D/E`, `get<N>(B)`, global bindings like `a1/a2`, and functions `test_globals`, `test_locals`, `test_bitfield`, `test_static_*`; checks assert backing storage layout, reference indirection, guard variables, and cleanup/atexit paths. Risk: this is one of the denser lowering tests because structured bindings desugar differently by source kind.
