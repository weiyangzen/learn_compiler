# Research: sources/llvm-project/clang/test/CodeGenCXX/references.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/references.cpp`
Large omnibus test for reference loads, temporary binding, lifetime extension, destructor sequencing, default-argument references, bit-fields, subobject binding, globals, and local static references. Important namespaces are `N1`–`N6` plus multiple PR regressions; integration-wise this is a dense smoke test for everyday reference CodeGen, and the main risk is subtle lifetime/destruction ordering rather than syntax.
