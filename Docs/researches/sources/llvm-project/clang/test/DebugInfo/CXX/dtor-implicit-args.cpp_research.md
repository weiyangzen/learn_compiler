# Research: sources/llvm-project/clang/test/DebugInfo/CXX/dtor-implicit-args.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/dtor-implicit-args.cpp`
Purpose: checks artificial implicit destructor args in debug info for Itanium (`vtt`) and MSVC (`should_call_delete`) ABIs. Key symbols are `B`, `A : virtual B`, global `a`, and the destructor subroutine-type checks. Study note: this is explicitly ABI-sensitive debug signature modeling.
