# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx20-module-part-1c.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx20-module-part-1c.cpp`
Purpose: integration test for importing module partitions and calling their exported/internal functions from the primary module interface. Important symbols are `Frob`, `Quux`, and `Wrap`; checks assert calls resolve to the module-mangled functions from the compiled partition PCMs. Study note: this verifies end-to-end partition consumption rather than just symbol spelling.
