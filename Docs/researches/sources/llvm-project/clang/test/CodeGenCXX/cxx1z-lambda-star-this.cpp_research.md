# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx1z-lambda-star-this.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx1z-lambda-star-this.cpp`
Purpose: verifies `[*this]` capture copies the full object while `[this]` stores a pointer, under MSVC mangling. Important symbols are `A::foo`, `B::bar`, and namespace globals forcing codegen; checks inspect closure type fields and the actual memcpy/store into the lambda object. Risk: closure layout and capture lowering are ABI-visible here.
