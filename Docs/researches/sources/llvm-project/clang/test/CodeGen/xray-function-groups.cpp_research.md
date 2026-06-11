# Research: sources/llvm-project/clang/test/CodeGen/xray-function-groups.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/xray-function-groups.cpp`
Tests deterministic partitioning of functions into XRay function groups and how that maps to `"xray-never"` unless explicitly always/never annotated. `foo`, `bar`, `yarr`, `always`, `never` are the probes; study value is in group selection affecting only unannotated functions.
