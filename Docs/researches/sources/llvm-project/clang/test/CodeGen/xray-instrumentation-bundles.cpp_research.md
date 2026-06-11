# Research: sources/llvm-project/clang/test/CodeGen/xray-instrumentation-bundles.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/xray-instrumentation-bundles.cpp`
Combinatorial bundle test for `function`, `custom`, `typed`, `function-entry`, and `function-exit` options, checking both builtin retention and function attributes. `alwaysInstrument` is the sole probe; this is the central integration test for XRay bundle composition, with obvious brittleness from many orthogonal options sharing one IR shape.
