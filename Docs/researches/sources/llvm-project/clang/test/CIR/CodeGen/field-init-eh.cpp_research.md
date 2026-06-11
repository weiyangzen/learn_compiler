# Research: sources/llvm-project/clang/test/CIR/CodeGen/field-init-eh.cpp

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/field-init-eh.cpp`
Constructor EH test where `Container` initializes a scalar field and then a non-trivial member before a potentially throwing body call. Important details are the byte-offset computation for `contained`, the `invoke`/landing-pad shape, and the unwind-time `Contained` destructor; risk is partial-construction cleanup correctness.
