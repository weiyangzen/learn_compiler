# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx1y-init-captures.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx1y-init-captures.cpp`
Purpose: regression test for C++14 lambda init-capture lowering, especially ctor/dtor sequencing and nested capture semantics. Important symbols are `S`, `f/g/h`, `init_capture_dtors`, and `global_lambda`; the `CHECK` blocks verify closure field stores, nested lambda capture-by-ref vs capture-by-copy, and that init-capture temporaries are not split into separate full-expressions. Integration/risk: this is tightly coupled to Clang lambda ABI/mangling and cleanup emission, so layout or lifetime changes can break many checks.
